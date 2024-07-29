# Prometheus Setup

## Step 1: Download and Install Prometheus

1. Download Prometheus:

```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.53.1/prometheus-2.53.1.linux-amd64.tar.gz
```

2. Extract the downloaded file:

```bash
tar xvfz prometheus-*.tar.gz
```

3. Move Prometheus binaries to the desired location:

```bash
sudo mv prometheus-2.53.1.linux-amd64 /usr/local/prometheus
```

4. Create symbolic links for easy access:

```bash
sudo ln -s /usr/local/prometheus/prometheus /usr/local/bin/prometheus
sudo ln -s /usr/local/prometheus/promtool /usr/local/bin/promtool
```

5. Create configuration directory and copy the configuration file:

```bash
sudo mkdir /etc/prometheus
sudo cp /usr/local/prometheus/prometheus.yml /etc/prometheus/
```

## Step 2: Create Prometheus User and Set Permissions

1. Create a Prometheus user:

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
```

2. Set ownership of Prometheus directories:

```bash
sudo chown -R prometheus:prometheus /usr/local/prometheus
sudo chown -R prometheus:prometheus /etc/prometheus
```

## Step 3: Configure Prometheus as a Systemd Service

1. Create the Prometheus service file:

```bash
sudo tee /etc/systemd/system/prometheus-langlearnbe.service > /dev/null <<EOL
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \\
    --config.file /etc/prometheus/langlearn-be.yml \\
    --storage.tsdb.path /var/lib/prometheus/ \\
    --web.console.templates=/usr/local/prometheus/consoles \\
    --web.console.libraries=/usr/local/prometheus/console_libraries \\
    --web.listen-address="0.0.0.0:9099"

[Install]
WantedBy=multi-user.target
EOL
```

2. Create data storage directory and set permissions:

```bash
sudo mkdir /var/lib/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus
```

3. Reload systemd, start and enable Prometheus service:

```bash
sudo systemctl daemon-reload
sudo systemctl start prometheus-langlearnbe
sudo systemctl enable prometheus-langlearnbe
```

## Step 4: Install and Configure Node Exporter

1. Download and extract Node Exporter:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvfz node_exporter-1.8.2.linux-amd64.tar.gz
cd node_exporter-1.8.2.linux-amd64
./node_exporter
```

## Step 5: Prometheus Configuration for Monitoring

1. Create Prometheus configuration file:

```bash
sudo tee /etc/prometheus/langlearn-be.yml > /dev/null <<EOL
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9099']

  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'application'
    static_configs:
      - targets: ['langlearn-deployment/prometheus/metrics']
EOL
```

## Step 6: Install and Configure PHP APCu

1. Install APCu extension:

```bash
sudo apt-get install php8.2-apcu -y
```

2. Enable APCu extension:

```bash
sudo bash -c 'echo "extension=apcu.so" > /etc/php/8.2/mods-available/apcu.ini'
sudo phpenmod apcu
```

3. Restart PHP-FPM and Nginx:

```bash
sudo systemctl restart php8.2-fpm
sudo systemctl restart nginx
```

## Step 7: Laravel Integration with Prometheus

1. Install Prometheus Client for PHP:

```bash
composer require promphp/prometheus_client_php
```

2. Create Prometheus Service Provider:

```php
php artisan make:provider PrometheusServiceProvider

// Add the following code to app/Providers/PrometheusServiceProvider.php

<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Prometheus\CollectorRegistry;
use Prometheus\Storage\APC;

class PrometheusServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(CollectorRegistry::class, function () {
            $adapter = new APC();
            return new CollectorRegistry($adapter);
        });
    }

    public function boot(): void
    {
        //
    }
}
```

3. Register the service provider in `config/app.php`:

```php
sed -i '/App\\Providers\\RouteServiceProvider::class,/a \ \ \ \ \ \ \ \ App\\Providers\\PrometheusServiceProvider::class,' config/app.php
```

4. Create Middleware for Monitoring Application Traffic and Response Times:

```php
php artisan make:middleware Prometheus/PrometheusMetricsMiddleware

// Add the following code to app/Http/Middleware/Prometheus/PrometheusMetricsMiddleware.php

<?php

namespace App\Http\Middleware\Prometheus;

use Closure;
use Prometheus\CollectorRegistry;

class PrometheusMetricsMiddleware
{
    protected $registry;

    public function __construct(CollectorRegistry $registry)
    {
        $this->registry = $registry;
    }

    public function handle($request, Closure $next)
    {
        if (!defined('LARAVEL_START')) {
            define('LARAVEL_START', microtime(true));
        }

        $response = $next($request);

        $counter = $this->registry->getOrRegisterCounter(
            'app',
            'requests_total',
            'Total number of requests',
            ['method', 'endpoint']
        );
        $counter->inc([$request->method(), $request->path()]);

        $histogram = $this->registry->getOrRegisterHistogram(
            'app',
            'request_duration_seconds',
            'Request duration in seconds',
            ['method', 'endpoint']
        );
        $histogram->observe(microtime(true) - LARAVEL_START, [$request->method(), $request->path()]);

        return $response;
    }
}
```

5. Add Middleware to `app/Http/Kernel.php`:

```php
'api' => [
    \Illuminate\Routing\Middleware\ThrottleRequests::class.':api',
    \Illuminate\Routing\Middleware\SubstituteBindings::class,
    \App\Http\Middleware\Prometheus\PrometheusMetricsMiddleware::class,
],
```

6. Configure Exception Handling for Monitoring:

```php
cat <<'EOL' > app/Exceptions/Handler.php
<?php

namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use Illuminate\Support\Facades\App;
use Prometheus\CollectorRegistry;
use Throwable;

class Handler extends ExceptionHandler
{
    protected $dontFlash = [
        'current_password',
        'password',
        'password_confirmation',
    ];

    public function register(): void
    {
        $this->reportable(function (Throwable $e) {
            $request = request();
            $registry = App::make(CollectorRegistry::class);
            $counter = $registry->getOrRegisterCounter(
                'app', 
                'errors_total', 
                'Total number of errors', 
                ['type', 'endpoint']
            );
            $counter->inc([get_class($e), $request->path()]);
            logger()->error($e);

            throw $e;
        });
    }
}
EOL
```

7. Create Metrics Controller:

```bash
php artisan make:controller Prometheus/MetricsController

// Add the following code to app/Http/Controllers/Prometheus/MetricsController.php

<?php

namespace App\Http\Controllers\Prometheus;

use App\Http\Controllers\Controller;
use Prometheus\CollectorRegistry;
use Prometheus\RenderTextFormat;

class MetricsController extends Controller
{
    protected $registry;

    public function __construct(CollectorRegistry $registry)
    {
        $this->registry = $registry;
    }

    public function metrics()
    {
        $renderer = new RenderTextFormat();
        $metrics = $renderer->render($this->registry->getMetricFamilySamples());

        return response($metrics, 200, ['Content-Type' => RenderTextFormat::MIME_TYPE]);
    }
}
```

8. Add Route for Metrics and Restrict Access to Localhost:

```php
<?php

namespace App\Http\Middleware\Prometheus;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class AllowLocalhostOnly
{
    public function handle(Request $request, Closure $next): Response
    {
        if (!$this->isLocalhost($request->ip())) {
            return response('Unauthorized.', 401);
        }
        return $next($request);
    }

    protected function isLocalhost($ip)
    {
        return in_array($ip, ['127.0.0.1', '::1']);
    }
}


## Step 8: Define Metrics Route and Restrict Access to Localhost

1. Add the following route to restrict Prometheus metrics access to localhost:

```php
Route::middleware([AllowLocalhostOnly::class])->group(function () {
    Route::get('/prometheus/metrics/' . env('PROMETHEUS_SECRET', 'tzUDnGrzj5j3vp0HSz0HKj3LNrYf1cj9'), [MetricsController::class, 'metrics']);
});
```

## Step 9: Nginx Configuration

1. Add the following Nginx server blocks to configure custom local domain names and directories:

### Configuration for `langlearn-api`:

```nginx
server {
    server_name langlearn-api;
    root /var/www/langlearnai-be/api/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

### Configuration for `langlearn-deployment`:

```nginx
server {
    server_name langlearn-deployment;
    root /var/www/langlearnai-be/deployment/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

### Configuration for `langlearn-staging`:

```nginx
server {
    server_name langlearn-staging;
    root /var/www/langlearnai-be/staging/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

## Step 10: Update `/etc/hosts` File

1. Add the following entries to your `/etc/hosts` file to complete the setup:

```
127.0.0.1 langlearn-api
127.0.0.1 langlearn-deployment
127.0.0.1 langlearn-staging
```

## Step 11: Restart Services

1. Restart the necessary services to apply the changes:

```bash
sudo systemctl restart php8.2-fpm
sudo systemctl restart nginx
sudo systemctl restart prometheus-langlearnbe
```
-------------------------------------------------------------------------------------------------------------------------------


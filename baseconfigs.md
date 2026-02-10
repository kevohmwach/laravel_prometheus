# Install Redis and PHP Driver
sudo apt update
sudo apt install redis-server -y

# Install PHP repository for latest PHP versions:
sudo add-apt-repository ppa:ondrej/php

# Install PHP-Redis extension:
sudo apt install php8.x-redis -y

# Enable redis server:
sudo systemctl enable redis-server
sudo systemctl start redis-server

# Verify all is good
redis-cli ping <PONG==SUCCESS>
php -m | grep redis <REDIS==SUCCESS>

<php --ini # Check configuration file location>


# Install laravel's prometheeus package for exposing metrics 
composer require iamfarhad/laravel-prometheus

# Publish the configuration file
php artisan vendor:publish --provider="Iamfarhad\LaravelPrometheus\PrometheusServiceProvider"
php artisan vendor:publish --tag="prometheus-config

# Update bootstrap/app to enable export of HTTP(Errors,latency.requesttotal)

# /*
<?php

use Iamfarhad\Prometheus\Http\Middleware\PrometheusMetricsMiddleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware): void {
        // This line captures the request rate, latency, and status codes
        $middleware->append(PrometheusMetricsMiddleware::class);
    })
    ->withExceptions(function (Exceptions $exceptions): void {
        //
    })->create();

# */
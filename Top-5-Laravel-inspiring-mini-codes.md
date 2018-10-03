I designed and developed more than 5 web apps with **Laravel**. As a result I have many mini code that I can share with you to inspire you and you can use them to improve your **projects**!

## 1- Optimizer middleware(enable Gzip & HTML compressor), Optimization.php :
This is a single file(**Laravel middleware**) you can add it to your project to **enabling Gzip** and **HTML compressing**. File name in repository is `Optimization.php` .
Please note that you should define this middleware in your `kernel.php` :

  `protected $routeMiddleware = [`

        'optimize' => \App\Http\Middleware\Optimization::class,

  
    ];
And: 

  `protected $middlewareGroups = [`

        .

        . 

        .


        'web' => [

            \App\Http\Middleware\Optimization::class,
        ],

        'api' => [
            'throttle:60,1',
            'optimize',
        ],
    ];

Please check your browser network inspector for **Content-Length** header before/after implement this code.

## 2- This Larvel mini code(Apache .htaccess) will help to: 
- Enable Gzip
- Caching requests
- Redirect from http to https, remove www and index.php, handle authorization header, remove trailing /
File name in repository is `.htaccess`

## 3- AppMailer.php , a simple class for sending emails:
`AppMailer.php` class is a simple class which is injectable(DI) to your Laravel classes. You can write custom methods for sending different types of mails in this class. You can use it to send welcome, contact us, ... mails, also. 

## 4- Session timeout handler for more security:
Session timeout handler is a Laravel middleware which will help you to prevent your users to be hacked. It will log out users immediately after a specified time that they are logged in. File in repository: `SessionTimeout.php`
Don't forget to add it to your `kernel.php` file and apply it to your routes:

`protected $routeMiddleware = [`
    `'timeout'       =>  \App\Http\Middleware\SessionTimeout::class,`
`];`

`Route::group([`
    `'prefix'        =>  'dashboard',`
    `'middleware'    =>  ['web', 'auth', 'timeout'],`
    `'namespace'     =>  'Dashboard',`
`], function() {`
`});`

## 5- Default order by for all eloquent models: 
This is a Laravel scope which will order your eloquent models automatically.
Files names in repository are: `OrderingTrait.php` , `OrderingScope.php`
How do I use it? 
First you should use trait in your model: 

`class Time extends Model`
`{`

    `use OrderingTrait;`

Then set what field you want to be used in order by:

`protected static $order = 'full_name';`

And finally direction of order by: 

`protected static $direction = 'desc';`

All done!
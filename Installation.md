# Installation on Laravel Cloud


Laravel Cloud is the easiest and recommended method to deploy ISCPP.

You dont need a production plan, the developer free plan is all you need and it will costs you proably less then 10 dollars a month to host ISCPP.

1. Create or login to your account on github.com and Fork this repository. (The fork is currently needed, because Laravel Cloud can only use own repositories)
2. Create or login to cloud.laravel.com
3. `New Application` and choose the forked repository
4. Add `Posgres 17` database
5. Click on the CPU Worker and enable `Scheduler` and add `php artisan queue:work database` as background job
6. Click deploy
7. Go do Settings > Deployment and add:
```
npm install
npm run build
```
8. Done - Check Settings > Domains for access



> I am currently not able to host instances for you, i will investigate that in the future.

# Local Installation

This is a PHP Laravel Application with Postgres as backend and based on the Laravel 12 Livewire starterkit. 
I target to be fully compatible with laravel cloud, for as easy as possible setup.

The following jobs need to run in the background:

```
php artisan schedule:run
php artisan queue:work

```

I am planning on creating a detailed doc on how to setup the application with laravel cloud as soon as the Multiuser is implemneted.

As long you can setup a local environment pretty use.
This is not the perfect way to do it. Just a quick one. If you have anything which can host laravel application go with that :)

1. Setup an Postgres, PHP, Compser, NPM
2. Clone the Github Reposoitory
3. Clone the .env.example to .env and fill it
4. run `php artisan migrate`
5. run `composer install`
6. run `php artisan key:generate`
7. run `php artisan optimize`

## Quick Local Testing

Run those commands in 3 terminals:


```
composer run dev
```

```
composer schedule:work
```

```
composer queue:listen
```

## Run as Server

Setup a cron or planned task to run the needed jobs in the background every minute

```
php artisan schedule:run
```

Setup a Task wich autostarts if fails with this

```
php artisan queue:work
```

Setup a Task wich autostarts if fails with this

```
php artisan serve
```
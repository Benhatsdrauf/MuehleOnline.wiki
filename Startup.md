## How to start the project localy

### Backend

Navigate to the backend directory:
```
cd /Backend
```

> :warning: **You need to start 3 seperate console to run all of the backend**: Be very careful here!

Start the Laravel Server:
```
php artisan serve
```

Start the Websocket Connection:
```
php artisan websockets:serve
```

Start the dev-mode Task Scheduler:
```
php artisan schedule:work
```

### Frontend

Navigate to the frontend directory:
```
cd /MuehleOnline
```

Start Svelte Application in dev-mode:
```
yarn dev
```

[Home Page](https://github.com/Benhatsdrauf/MuehleOnline/wiki)
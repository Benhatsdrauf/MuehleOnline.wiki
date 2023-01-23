# Welcome to the MuehleOnline wiki!

## Game Board

<pre>
  0--------------1-------------2  
  |              |             |
  |      8-------9------10     | 
  |      |       |       |     |
  |      |  16--17--18   |     |
  |      |   |       |   |     |
  |      |   |       |   |     |
  7-----15--23      19--11-----3
  |      |   |       |   |     |
  |      |   |       |   |     |
  |      |  22--21--20   |     |
  |      |       |       |     |
  |     14------13------12     |
  |              |             |
  6--------------5-------------4
</pre>

Inspired by [@worenga](https://github.com/worenga) -> [GitHub Repo](https://github.com/worenga/nine-mens-morris-challenge/blob/master/src/game/NineMensMorrisGameConfiguration.js)


## Database

This is the Database structure we came up with for our project.

![Db_Diagram_New](https://user-images.githubusercontent.com/104972638/207023822-9e799858-0017-4108-b985-186b2237bc4c.PNG)

Old db-diagram :
![Db_Diagram](https://user-images.githubusercontent.com/104972638/205599842-29b0d0e5-2dd9-4978-bd56-f4d9d9feab94.PNG)



## Start Project

### Backend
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
php artisan schedule:run
```

### Frontend

Start Svelte Application in dev-mode:
```
yarn dev
```



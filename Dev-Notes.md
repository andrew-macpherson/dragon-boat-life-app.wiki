## Development server

**APP**

cd ~/dbl
git pull origin develop

cd ~/dbl/app

npm install

REACT_APP_ENV=development npm run build

**API**

cd ~/dbl/api

## to stop api...we need to get the process ID

pm2 list

##use the id as the id or the name

pm2 stop $id

npm install

pm2 start $id

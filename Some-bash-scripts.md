# To fast-excute

Path tree:<br>
At path ~/
zoj<br>
| zoj       // [zoj server](https://github.com/sky-develop-team/zoj)<br>
\ zoj-judge // [zoj judger](https://github.com/sky-develop-team/zoj-judge)<br>

## To fast-update ZOJ in branch Develop by wget

update_dev.sh
```bash
rm -f Develop
wget https://codeload.github.com/sky-develop-team/zoj/zip/Develop
unzip Develop
echo UNZIPOK
killall node
cp -rf ./zoj-Develop/* ./zoj/zoj/
rm -rf ./zoj-Develop
~/start.sh
```

## To fast-update ZOJ in branch Develop by wget

update_master.sh
```bash
rm -f master
wget https://codeload.github.com/sky-develop-team/zoj/zip/master
unzip master
echo UNZIPOK
killall node
cp -rf ./zoj-master/* ./zoj/zoj/
rm -rf ./zoj-master
~/start.sh
```

## To fast-(re)start ZOJ

start.sh
```bash
killall node
killall screen
cd ~/zoj/zoj
screen -dm npm start
cd ../zoj-judge
screen -dm node judger.js
echo STARTED
```

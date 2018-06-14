## Batch server

### Get Log File
1. SSH Public Key 생성
2. SSH Public Key 등록 - get logFile from remote server
3. batch job 실행 (**/home1/irteam/scripts/get_log_file.sh**)
```
rsync -avz --exclude-from '/home1/irteam/logs/config/pattern.txt' 'irteam@remoteServerHostName:/dir/*/file.log' '/local/dir/'$DATE
```

### Filebeat, Logstash 
1. Filebeat 실행 
2. Logstash 실행 

  ##### Log Data exam - one row
    * YYYY-MM-DD 16:41:45 [text] INFO  query - exam_text .. 중략 .. A=A, B=B

  ##### Log Data info
    - Date, A, B => Parse Log Data

3. Logstash error log
  - /localDir/logs/logstash-plan.log

### crontab batch job
1. 각각 Job 등록 및 실행
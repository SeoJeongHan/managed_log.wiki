## Filebeat - 6.1.1
- filebeat 실행전 /filebeat/data/registry 파일을 삭제 후 실행해야 한다.
- stop : kill -9 'filebeat PID'
```
[irteam@hostname 14:57 오후~/apps]$wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.1.1-linux-x86_64.tar.gz
[irteam@hostname 14:57 오후~/apps]$tar xvzf filebeat-6.1.1-linux-x86_64.tar.gz
[irteam@hostname 14:57 오후~/apps]$ln -s filebeat-6.1.1-linux-x86_64 filebeat
[irteam@hostname 14:57 오후~/apps/filebeat]$mv ./filebeat.yml ./filebeat.yml.org
[irteam@hostname 14:57 오후~/apps/filebeat]$vim filebeat.yml
     
filebeat.prospectors:
 
- type: log
  enabled: true
  paths:
    - /home1/irteam/logs/chatbot-batch/*/query*
  document_type: query_log
 
output.logstash:
  hosts: ["127.0.0.1:5044"] //logstash install server IP : port
 
 
[irteam@cvapi01.hb 04:53 오후~/apps/filebeat]$chmod 600 ./filebeat.yml
[irteam@cvapi01.hb 04:53 오후~/apps/filebeat]$./filebeat -e -c filebeat.yml -d publish &
```

## Logstash - 6.1.1
- logstash JDBC output plugin : https://github.com/theangryangel/logstash-output-jdbc
- stop : kill -9 'logstash PID'
```

[irteam@hostname 14:57 오후~/apps]$wget https://artifacts.elastic.co/downloads/logstash/logstash-6.1.1.tar.gz
[irteam@hostname 14:57 오후~/apps]$tar xvzf logstash-6.1.1.tar.gz
[irteam@hostname 14:57 오후~/apps/logstash/config]$vim chatbot_query_log.conf
 
    input {
        beat{
            poat=> 5044
            type=> "query_log"
        }
    }
    filter {
      grok { //log file parsing filter regex
        match => { "message" => "%{TIMESTAMP_ISO8601:create_date} \[%{DATA:query_name}\] %{WORD:log_type}  %{WORD:query} %{USER:ident} %{USER:chatlog}\    u241B(?:domainCode=%{USER:domain_code})\u241B(?:userCode=%{DATA:user_code})\u241B(?:%{DATA:etc})"}
      }
    }
    output {
        jdbc {
            driver_class => "com.mysql.jdbc.Driver"
            connection_string => "jdbc:mysql://localhost:13306/mogli?user=admin01&password=1234" //DB Connection Info
            statement => [ "INSERT INTO session_stats (create_date, domain_id, user_id) VALUES(?, ?, ?)", "create_date", "domain_id", "user_id"]
        }
    }
 
[irteam@cpbean01.hb 02:38 오후~/apps/logstash]$nohup ./bin/logstash -f ./config/chatbot_query_log.conf --config.reload.automatic > /dev/null 2>&1 &
```
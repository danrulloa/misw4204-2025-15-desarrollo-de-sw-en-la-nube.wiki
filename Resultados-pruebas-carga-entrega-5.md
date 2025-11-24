# 4MB
## 20:35

ubuntu@ip-172-31-65-7:~$ k6 run 0unaPeticion.js

         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/

     execution: local
        script: 0unaPeticion.js
        output: -

     scenarios: (100.00%) 1 scenario, 1 max VUs, 10m30s max duration (incl. graceful stop):
              * default: 1 iterations shared among 1 VUs (maxDuration: 10m0s, gracefulStop: 30s)



  █ TOTAL RESULTS

    checks_total.......: 1       23.998469/s
    checks_succeeded...: 100.00% 1 out of 1
    checks_failed......: 0.00%   0 out of 1

    ✓ upload status ok

    HTTP
    http_req_duration..............: avg=29.64ms min=29.64ms med=29.64ms max=29.64ms p(90)=29.64ms p(95)=29.64ms
      { expected_response:true }...: avg=29.64ms min=29.64ms med=29.64ms max=29.64ms p(90)=29.64ms p(95)=29.64ms
    http_req_failed................: 0.00%  0 out of 1
    http_reqs......................: 1      23.998469/s

    EXECUTION
    iteration_duration.............: avg=41.54ms min=41.54ms med=41.54ms max=41.54ms p(90)=41.54ms p(95)=41.54ms
    iterations.....................: 1      23.998469/s

    NETWORK
    data_received..................: 360 B  8.6 kB/s
    data_sent......................: 3.6 MB 87 MB/s
`



running (00m00.0s), 0/1 VUs, 1 complete and 0 interrupted iterations
default ✓ [======================================] 1 VUs  00m00.0s/10m0s  1/1 shared iters

## 20:39
ubuntu@ip-172-31-65-7:~$ k6 run 1sanidad.js

         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/

     execution: local
        script: 1sanidad.js
        output: -

     scenarios: (100.00%) 1 scenario, 5 max VUs, 1m30s max duration (incl. graceful stop):
              * default: Up to 5 looping VUs for 1m0s over 1 stages (gracefulRampDown: 30s, gracefulStop: 30s)



  █ THRESHOLDS

    http_req_duration
    ✓ 'p(95)<5000' p(95)=225.97ms

    http_req_sending
    ✓ 'p(95)<3000' p(95)=6.22ms

    http_req_waiting
    ✓ 'p(95)<4000' p(95)=221.36ms


  █ TOTAL RESULTS

    checks_total.......: 1083    18.015481/s
    checks_succeeded...: 100.00% 1083 out of 1083
    checks_failed......: 0.00%   0 out of 1083

    ✓ upload status ok

    CUSTOM
    timing_blocked.................: min=0.003677   avg=0.015413    med=0.007924    p(90)=0.011379    p(95)=0.019811    p(99)=0.11173  
    timing_connecting..............: min=0          avg=0.002728    med=0           p(90)=0           p(95)=0           p(99)=0        
    timing_receiving...............: min=0.038512   avg=0.851763    med=0.27852     p(90)=2.346328    p(95)=3.613292    p(99)=7.856848 
    timing_sending.................: min=1.611427   avg=3.356262    med=2.927134    p(90)=4.412721    p(95)=6.221842    p(99)=11.957715
    timing_waiting.................: min=21.599074  avg=130.489487  med=133.477402  p(90)=212.526776  p(95)=221.369963  p(99)=264.320542
    upload_rate_mb_s...............: min=135.275354 avg=1184.575214 med=1177.950849 p(90)=1660.975638 p(95)=1768.675713 p(99)=1919.574805

    HTTP
    http_req_duration..............: min=26.99ms    avg=134.69ms    med=136.74ms    p(90)=218.25ms    p(95)=225.97ms    p(99)=269.85ms 
      { expected_response:true }...: min=26.99ms    avg=134.69ms    med=136.74ms    p(90)=218.25ms    p(95)=225.97ms    p(99)=269.85ms 
    http_req_failed................: 0.00%  0 out of 1083
    http_reqs......................: 1083   18.015481/s

    EXECUTION
    iteration_duration.............: min=31.02ms    avg=138.78ms    med=141.11ms    p(90)=222.11ms    p(95)=230.87ms    p(99)=273.93ms 
    iterations.....................: 1083   18.015481/s
    vus............................: 4      min=1         max=4
    vus_max........................: 5      min=5         max=5

    NETWORK
    data_received..................: 390 kB 6.5 kB/s
    data_sent......................: 3.9 GB 65 MB/s




running (1m00.1s), 0/5 VUs, 1083 complete and 0 interrupted iterations
default ✓ [======================================] 0/5 VUs  1m0s

## 20:41
ubuntu@ip-172-31-65-7:~$ k6 run 2escalamiento.js

         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/

     execution: local
        script: 2escalamiento.js
        output: -

     scenarios: (100.00%) 1 scenario, 5 max VUs, 8m30s max duration (incl. graceful stop):
              * default: Up to 5 looping VUs for 8m0s over 2 stages (gracefulRampDown: 30s, gracefulStop: 30s)



  █ THRESHOLDS

    http_req_duration
    ✓ 'p(95)<1000' p(95)=297.69ms


  █ TOTAL RESULTS

    checks_total.......: 9645    20.086472/s
    checks_succeeded...: 100.00% 9645 out of 9645
    checks_failed......: 0.00%   0 out of 9645

    ✓ upload status ok

    CUSTOM
    timing_blocked.................: min=0.003405  avg=0.012898    med=0.007886    p(90)=0.011933    p(95)=0.017877    p(99)=0.059119  
    timing_connecting..............: min=0         avg=0.001974    med=0           p(90)=0           p(95)=0           p(99)=0         
    timing_receiving...............: min=0.026451  avg=1.718749    med=0.703531    p(90)=4.866886    p(95)=6.80743     p(99)=11.889622 
    timing_sending.................: min=1.505011  avg=4.254487    med=3.227385    p(90)=7.167727    p(95)=9.452226    p(99)=16.578403 
    timing_waiting.................: min=18.164159 avg=191.998992  med=222.71502   p(90)=276.893858  p(95)=289.658487  p(99)=383.860285
    upload_rate_mb_s...............: min=39.615085 avg=1043.970211 med=1068.363391 p(90)=1578.355557 p(95)=1713.839553 p(99)=1911.119474

    HTTP
    http_req_duration..............: min=22.06ms   avg=197.97ms    med=229.5ms     p(90)=284.13ms    p(95)=297.69ms    p(99)=389.98ms  
      { expected_response:true }...: min=22.06ms   avg=197.97ms    med=229.5ms     p(90)=284.13ms    p(95)=297.69ms    p(99)=389.98ms  
    http_req_failed................: 0.00%  0 out of 9645
    http_reqs......................: 9645   20.086472/s

    EXECUTION
    iteration_duration.............: min=24.95ms   avg=202.2ms     med=233.66ms    p(90)=288.85ms    p(95)=301.99ms    p(99)=394.65ms  
    iterations.....................: 9645   20.086472/s
    vus............................: 5      min=1         max=5
    vus_max........................: 5      min=5         max=5

    NETWORK
    data_received..................: 3.5 MB 7.2 kB/s
    data_sent......................: 35 GB  73 MB/s




running (8m00.2s), 0/5 VUs, 9645 complete and 0 interrupted iterations
default ✓ [======================================] 0/5 VUs  8m0s

## 20:51
ubuntu@ip-172-31-65-7:~$ k6 run 3sostenidaCorta.js

         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/

     execution: local
        script: 3sostenidaCorta.js
        output: -

     scenarios: (100.00%) 1 scenario, 5 max VUs, 5m31s max duration (incl. graceful stop):
              * default: Up to 5 looping VUs for 5m1s over 2 stages (gracefulRampDown: 30s, gracefulStop: 30s)



  █ TOTAL RESULTS

    checks_total.......: 15324   50.87908/s
    checks_succeeded...: 100.00% 15324 out of 15324
    checks_failed......: 0.00%   0 out of 15324

    ✓ upload status ok

    HTTP
    http_req_duration..............: avg=93.91ms min=21.64ms med=63.12ms max=1.09s p(90)=190.3ms  p(95)=212.16ms
      { expected_response:true }...: avg=93.91ms min=21.64ms med=63.12ms max=1.09s p(90)=190.3ms  p(95)=212.16ms
    http_req_failed................: 0.00%  0 out of 15324
    http_reqs......................: 15324  50.87908/s

    EXECUTION
    iteration_duration.............: avg=98.06ms min=24.48ms med=67.73ms max=1.1s  p(90)=194.33ms p(95)=216.21ms
    iterations.....................: 15324  50.87908/s
    vus............................: 5      min=4          max=5
    vus_max........................: 5      min=5          max=5

    NETWORK
    data_received..................: 5.5 MB 18 kB/s
    data_sent......................: 55 GB  184 MB/s




running (5m01.2s), 0/5 VUs, 15324 complete and 0 interrupted iterations
default ✓ [======================================] 0/5 VUs  5m1s

<img width="2335" height="508" alt="image" src="https://github.com/user-attachments/assets/b0aae258-3308-4d2c-9661-7408d7d997e1" />

<img width="2079" height="491" alt="image" src="https://github.com/user-attachments/assets/a814af7f-89a9-4e5b-91c5-b973d5e4fe5e" />

<img width="2059" height="554" alt="image" src="https://github.com/user-attachments/assets/f54857ae-1505-4164-ad38-471d74133b3f" />

<img width="2059" height="483" alt="image" src="https://github.com/user-attachments/assets/f8435f83-ac6f-4560-a3eb-c169405a9b46" />

<img width="2067" height="679" alt="image" src="https://github.com/user-attachments/assets/67b45ed4-ed2c-4c20-bdd8-510dd0ced247" />

<img width="1808" height="786" alt="image" src="https://github.com/user-attachments/assets/9ad56aa1-8f42-46eb-813a-3c58ca11002e" />

<img width="1802" height="824" alt="image" src="https://github.com/user-attachments/assets/20503f10-4645-4fa7-8b42-818e9ee2915a" />

<img width="2317" height="801" alt="image" src="https://github.com/user-attachments/assets/421c011b-6d68-49a2-ac3a-687b91ebe03c" />

`SELECT`
  `COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0)                              AS processed_60m_total,`
  `ROUND(COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0) / 60.0, 2)            AS avg_per_min_60m,`
  `ROUND(COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0) / 3600.0, 3)          AS avg_per_sec_60m,`

  `COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0)                               AS processed_5m_total,`
  `ROUND(COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0) / 5.0, 2)              AS avg_per_min_5m,`
  `ROUND(COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0) / 300.0, 3)            AS avg_per_sec_5m,`

  `COALESCE(SUM(CASE WHEN c.bucket = '1m' THEN c.cnt END), 0)                               AS processed_last_minute,`
  `ROUND(COALESCE(SUM(CASE WHEN c.bucket = '1m' THEN c.cnt END), 0) / 60.0, 3)             AS per_sec_last_minute`
`FROM (`
  `SELECT '60m' AS bucket, COUNT(*)::numeric AS cnt`
  `FROM videos`
  `WHERE status = 'processed'`
    `AND processed_at >= now() - interval '60 minutes'`

  `UNION ALL`

  `SELECT '5m' AS bucket, COUNT(*)::numeric AS cnt`
  `FROM videos`
  `WHERE status = 'processed'`
    `AND processed_at >= now() - interval '5 minutes'`

  `UNION ALL`

  `SELECT '1m' AS bucket, COUNT(*)::numeric AS cnt`
  `FROM videos`
  `WHERE status = 'processed'`
    `AND processed_at >= date_trunc('minute', now()) - interval '1 minute'`
    `AND processed_at <  date_trunc('minute', now())`
`) AS c;`

`{`
`"SELECT\r\n  COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0)                              AS processed_60m_total,\r\n  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0) \/ 60.0, 2)            AS avg_per_min_60m,\r\n  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0) \/ 3600.0, 3)          AS avg_per_sec_60m,\r\n\r\n  COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0)                               AS processed_5m_total,\r\n  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0) \/ 5.0, 2)              AS avg_per_min_5m,\r\n  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0) \/ 300.0, 3)            AS avg_per_sec_5m,\r\n\r\n  COALESCE(SUM(CASE WHEN c.bucket = '1m' THEN c.cnt END), 0)                               AS processed_last_minute,\r\n  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '1m' THEN c.cnt END), 0) \/ 60.0, 3)             AS per_sec_last_minute\r\nFROM (\r\n  SELECT '60m' AS bucket, COUNT(*)::numeric AS cnt\r\n  FROM videos\r\n  WHERE status = 'processed'\r\n    AND processed_at >= now() - interval '60 minutes'\r\n\r\n  UNION ALL\r\n\r\n  SELECT '5m' AS bucket, COUNT(*)::numeric AS cnt\r\n  FROM videos\r\n  WHERE status = 'processed'\r\n    AND processed_at >= now() - interval '5 minutes'\r\n\r\n  UNION ALL\r\n\r\n  SELECT '1m' AS bucket, COUNT(*)::numeric AS cnt\r\n  FROM videos\r\n  WHERE status = 'processed'\r\n    AND processed_at >= date_trunc('minute', now()) - interval '1 minute'\r\n    AND processed_at <  date_trunc('minute', now())\r\n) AS c": [`
	`{`
		`"processed_60m_total" : 695,`
		`"avg_per_min_60m" : 11.58,`
		`"avg_per_sec_60m" : 0.193,`
		`"processed_5m_total" : 695,`
		`"avg_per_min_5m" : 139.00,`
		`"avg_per_sec_5m" : 2.317,`
		`"processed_last_minute" : 0,`
		`"per_sec_last_minute" : 0.000`
	`}`
`]}`


|processed_60m_total|avg_per_min_60m|avg_per_sec_60m|processed_5m_total|avg_per_min_5m|avg_per_sec_5m|processed_last_minute|per_sec_last_minute|
|-------------------|---------------|---------------|------------------|--------------|--------------|---------------------|-------------------|
|1.733              |28,88          |0,481          |1.733             |346,6         |5,777         |0                    |0                  |

# 50MB
## 22:00
ubuntu@ip-172-31-65-7:~$ k6 run 0unaPeticion.js

         /\      Grafana   /‾‾/
    /\  /  \     |\  __   /  /
   /  \/    \    | |/ /  /   ‾‾\
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/

     execution: local
        script: 0unaPeticion.js
        output: -

     scenarios: (100.00%) 1 scenario, 1 max VUs, 10m30s max duration (incl. graceful stop):
              * default: 1 iterations shared among 1 VUs (maxDuration: 10m0s, gracefulStop: 30s)



  █ TOTAL RESULTS

    checks_total.......: 1       1.66976/s
    checks_succeeded...: 100.00% 1 out of 1
    checks_failed......: 0.00%   0 out of 1

    ✓ upload status ok

    HTTP
    http_req_duration..............: avg=479.02ms min=479.02ms med=479.02ms max=479.02ms p(90)=479.02ms p(95)=479.02ms
      { expected_response:true }...: avg=479.02ms min=479.02ms med=479.02ms max=479.02ms p(90)=479.02ms p(95)=479.02ms
    http_req_failed................: 0.00% 0 out of 1
    http_reqs......................: 1     1.66976/s

    EXECUTION
    iteration_duration.............: avg=598.74ms min=598.74ms med=598.74ms max=598.74ms p(90)=598.74ms p(95)=598.74ms
    iterations.....................: 1     1.66976/s

    NETWORK
    data_received..................: 360 B 601 B/s
    data_sent......................: 51 MB 85 MB/s




running (00m00.6s), 0/1 VUs, 1 complete and 0 interrupted iterations
default ✓ [======================================] 1 VUs  00m00.6s/10m0s  1/1 shared iters


## Demo Script

1. ./scripts/start.sh        (network, volume, PostgreSQL, build, run)
2. ./scripts/status.sh       (containers, network, volume)
3. ./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
4. ./sis list
5. ./sis update --id 1001 --email ali.yilmaz@school.edu
6. ./sis add --id 1002 --name Ayse1 --surname Demir --dept EEE --email ayse@school.edu   (rejected by validation)
7. ./sis delete --id 1001
8. ./scripts/test.sh         (19 tests)
9. ./scripts/stop.sh
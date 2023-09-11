# Proton smoke tests structure
Proton smoke tests are located in the folder: proton/tests/stream/test_stream_smoke, overall structure lays in:

```
proton    
│
└───tests
    │
    └───stream
        │   ci_runner.py
        │   ...
        └───helpers
        │   │   rockets.py 
        │   │   ... 
        │        
        └───test_stream_smoke
            │   test_query_smoke.py
            │   0000_smoke_case.json
            │   0001_view_case.json
            │   ...
            │   0014_versioned_kv_case.json
            │   ...
            └───configs
                │   config.json
                │   docker-compose.yaml
    

```


**The main components includes:**
## 1. ci_runner.py
The main entrance of smoke tests, it will scan all the folders specified in **_--test_folders_** for the test_suite files (0000_smoke_case.json, ..., 0099_fixed_issues.json) in the stream folder and run tests based on the command parameters, main parameters are:
- settings: nativelog or redp, that's for specify what proton environments will the tests run on, ci_runner.py will start one process per setting to run all the test suites, for example when settings=nativelog,redp, ci_runner.py will created 2 kinds of deployments to run all the test suites, one is for nativelog setting and another is for redp setting, if run ci_runner.py without settings specified, ci_runner.py will start a process to run test suites on nativelog setting
- debug: means open all the debug log, by default only info log is printed if no --debug specified when running ci_runner.py
- local: means run the tests in local mode in which ci_runner.py will not create proton environments, will not install proton python client and will not upload any reports to aws s3
- test_suites: specify which tests suites will be run, if no test_suties specified, ci_runner.py will run all the test suites 
- id: specify ids of test cases to be run, usually the test_suites need to be specified with id together, otherwise ci_runner.py will try to run all test cases with the id in all test suites that's meaningless
- help: show this help message and exit.
### how to start ci_runner.py
Download [clickhouse-driver-0.2.4.tar.gz](https://s3.console.aws.amazon.com/s3/object/tp-internal?region=us-west-1&prefix=proton/proton-python-driver/clickhouse-driver-0.2.4.tar.gz) and run `pip install clickhouse-driver-0.2.4.tar.gz`.
Enter the test/stream/test_stream_smoke folder：

- local： run `../python3 ci_runner.py --local --debug`, it will run all the test suites on the nativelog settings. Note that proton-server must be started locally before running ci_runner.py.

- not-locol: enter test_stream_smoke folder and run `python3 ../ci_runner.py --debug --settings=nativelog,redp`, note that need to login to docker_hub. It will run all the test suites on the nativelog and redp settings.

#### some tips

* Env docker compose up failure...
  * run `docker login -u timeplus`

* botocore.exceptions.NoCredentialsError: Unable to locate credentials...
  * [Installing or updating the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  * [aws cli configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html)

* PermissionError: Permission denied: '/home/xx/xx/proton/tests/stream/proton-redp/datas/access'...
  * enter test_stream_smoke/configs folder and run `./env_clean.sh`.

## 2. helpers
The main libs proton smoke tests uses is rockets.py

## 3. test_stream_smoke
All the proton functional smoke tests.
- configs: config.json contains all the test environment configuration information for the **settings** including rest_settings which is about URIs of rest endpoints, proton informations (proton_server, proton_server_native_port, proton_admin, proton_server_contain_name) needed by the test scripts. For example there is a json object of "redp" in configs.json, when settings=redp 

# How to Log In to a Running EC2 Machine

If you are using Proton CI, you can log in to the EC2 machine to check the progress of the program execution. Follow these steps to connect to your EC2 instance:

1. In the `Start self-hosted EC2 runner` step of the GitHub Action, obtain the EC2 instance ID that is currently running.
![截屏2023-03-28 14 05 45](https://user-images.githubusercontent.com/93511697/228143684-2a4dc938-4b66-4dc9-a4d0-1aa54357faf7.png)
2. Query the AWS platform to find the corresponding EC2 instance ID and obtain the public IP address.
3. Use the `perf_long.pem` key to log in to the remote machine.

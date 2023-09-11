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

Proton stream smoke test leverage Pytest as main test automation framework.
**The main components includes:**
## 1. ci_runner.py
The main entrance of smoke tests, it will scan all the folders specified in **_--test_folders_** for the test suite files (end with .json or .yaml or .yml such as 0000_smoke_case.json, ..., 0099_fixed_issues.json) in the stream folder and run tests based on the command parameters, main parameters are:
- **--local**: specify if ci_runner runs the tests in local mode, ci_runner.py will assume proton env is ready and Timeplus edition of clickhouse python driver is installed therefore won't use docker-compose to create proton environments or install proton python client. If no **_--local_** specified ci_runner will use docker-compose to create several proton dockers and try to install the Timeplus edition of clickhouse python driver and distribute test suite running on proton containers evenly. 
- **--settings**: nativelog or redp, specify which proton stream store settings will be tested. Proton has 2 types of stream store, one is to use own nativelog stream store and another is to use external kafka or redpanda as stream store. Under nativelog setting ci_runner will create nativelog stream store based proton container deployments and under redp setting ci_runner will create redpanda stream store based proton deployments. By specifying **_--settings=nativelog_** or **_--settings=redp_** or **_--settings=nativelog,redp_**, you could let ci_runner to proton container deployments for nativelog stream store setting or redpanda stream store setting or both and run all test suites on proton deployments in parallel.
- **--test_folders**: specify which folders ci_runner.py should scan for test suite files
- **--debug**: means open all the debug log, by default only info log is printed if no --debug specified when running ci_runner.py
- **--no_retry**: 
- **--test_suites**: specify which tests suites will be run, if no test_suties specified, ci_runner.py will run all the test suites 
- **--id**: specify ids of test cases to be run, usually the test_suites need to be specified with id together, otherwise ci_runner.py will try to run all test cases with the id in all test suites that's meaningless
- **--help**: show this help message and exit.

**how to start ci_runner.py**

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

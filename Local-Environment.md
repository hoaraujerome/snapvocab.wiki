# Useful Commands
* Update the CI/CD pipeline: 

`./updateCicdPipeline.sh`

* Deploy the stacks to DEV environment: 

`npm run build && npx cdk deploy SnapvocabStatefulStack-DEV --outputs-file ./cdk-exports.json`

`awk 'NR==1,/-DEV/{sub(/-DEV/, "")} 1' ./cdk-exports.json > ./website/cdk-exports.json`

`cd website/ && npm run build && cd ..`

`npx cdk deploy SnapvocabStaticStack-DEV`

* Run the SPA locally

`cd website/ && npm run lint && npm run serve`
John lewis Technical Test 

provide list of products having price reduction and apply appropriate data decoration and provide as a rest output 

project Introduction 👍 
project is build using maven and consists of different modules to facilitate easier code development and separate concerns 

**jl-rest-clients** - used to create connection to rest end points and extract the product catalog

**product-pricing-engine-endpoint-ms** - this project exposes the massaged data in rest format and call the rest client services 

**jl-utils** - is responsible to convert json string to respective java POJO classes , as models were not provided 

**product-pricing-test-suit** - contains BDD user stories and acceptance criteria , this is live test framework to test all moving parts and assure that all acceptance criteria's are meet 

**pricing-engine** - parent maven project encapsulating all sub modules 


Running the project 👍 
a) make a git check out using eclipse  from the feature branch https://github.com/VishwasRaiborde/jl-test/tree/product-price-reduction-feature-submission

b) build the parent project using : mvn clean package install 
c) once the project is build and all dependencies are resolved 
d) run 
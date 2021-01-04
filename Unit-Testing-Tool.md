# Mocha
## Introduction
Mocha is an old and widely used testing framework for node applications. It supports asynchronous operations like callbacks, promises, and async/await. It is a highly extensible and customizable framework that supports different assertions and mocking libraries.
## Installation
To install it, open command prompt and type the following command:  
![Screenshot 2021-01-04 112017](https://user-images.githubusercontent.com/62658673/103507530-9e677b00-4e89-11eb-90bc-1f06695513d7.png)
## How to use Mocha?
In order to use this framework in your application:

* Open the root folder of your project and create a new folder called test in it.
* Inside the test folder, create a new file called test.js which will contain all the code related to testing.
* open package.json and add the following line in the scripts block.
![Screenshot 2021-01-04 123946](https://user-images.githubusercontent.com/62658673/103507700-f3a38c80-4e89-11eb-8784-e1d164005006.png)
## Example
```
// Requiring module 
const assert = require('assert'); 
  
// We can group similar tests inside a describe block 
describe("Simple Calculations", () => { 
  before(() => { 
    console.log( "This part executes once before all tests" ); 
  }); 
  
  after(() => { 
    console.log( "This part executes once after all tests" ); 
  }); 
      
  // We can add nested blocks for different tests 
  describe( "Test1", () => { 
    beforeEach(() => { 
      console.log( "executes before every test" ); 
    }); 
      
    it("Is returning 5 when adding 2 + 3", () => { 
      assert.equal(2 + 3, 5); 
    }); 
  
    it("Is returning 6 when multiplying 2 * 3", () => { 
      assert.equal(2*3, 6); 
    }); 
  }); 
  
  describe("Test2", () => { 
    beforeEach(() => { 
      console.log( "executes before every test" ); 
    }); 
      
    it("Is returning 4 when adding 2 + 3", () => { 
      assert.equal(2 + 3, 4); 
    }); 
  
    it("Is returning 8 when multiplying 2 * 4", () => { 
      assert.equal(2*4, 8); 
    }); 
  }); 
}); 
```
Copy the above code and paste it in the test.js file that we have created before. To run these tests, open the command prompt in the root directory of the project and type the following command: \
```
npm run test
```
### Output
![Screenshot217](https://user-images.githubusercontent.com/62658673/103508981-49793400-4e8c-11eb-8282-c34fbbb79b1e.png)
## What is Chai?
Chai is an assertion library that is often used alongside Mocha. It can be used as a TTD (Test Driven Development) / BDD (Behavior Driven Development) assertion library for Node.js that can be paired up with any testing framework based on JavaScript. Similar to assert.equal() statement in the above code, we can use Chai to write tests like English sentences.
\
To install it, open the command prompt in the root directory of the project and type the following command:
```
npm install chai
```
### Example:
```
const expect = require('chai').expect; 

describe("Testing with chai", () => { 
	it("Is returning 4 when adding 2 + 2", () => { 
	expect(2 + 2).to.equal(4); 
	}); 

	it("Is returning boolean value as true", () => { 
	expect(5 == 5).to.be.true; 
	}); 
	
	it("Are both the sentences matching", () => { 
	expect("This is working").to.equal('This is working'); 
	}); 
}); 
```
### Output:
![Screenshot219](https://user-images.githubusercontent.com/62658673/103509136-9ceb8200-4e8c-11eb-8614-106960e67052.png)

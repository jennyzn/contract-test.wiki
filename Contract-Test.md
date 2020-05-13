### What's the contract test?
**Contract testing** is a technique for testing an integration point by checking each application in isolation to ensure the messages it sends or receives conform to a shared understanding that is documented in a "contract".

For applications that communicate via HTTP, these "messages" would be the HTTP request and response, and for an application that used queues, this would be the message that goes on the queue.

In practice, a common way of implementing contract tests is to **check that all the calls to your test doubles return the same results as a call to the real application would**. [_ref_](https://docs.pact.io/)

### Problem:
One of the most common cases of using a TestDouble is when you are communicating with an external service. Typically such services are being maintained by a different team, they may be subject to slow, and unreliable networks, and maybe unreliable themselves. That's why a test double is handy, it stops your own tests from being slow and unreliable. But testing against a double always raises the question of whether the double is indeed an accurate representation of the external service, and what happens if the external service changes its contract? [ref](https://martinfowler.com/bliki/ContractTest.html)

### Usage: 
Explicitly verify the double is indeed an accurate representation of the external service [ref](https://martinfowler.com/bliki/ContractTest.html)
![](https://martinfowler.com/bliki/images/contractTest/sketch.png)

### Where and what's the frequency to run cases:
key points: 
* separate integration tests in the CI build pipeline so that external outages don't block development.
* running just once a day is plenty

A good way to deal with this is to run your own tests against the double, but to periodically run a separate set of contract tests that checks all the calls against your test doubles return the same results as a call to the external service would. A failure in any of these contract tests implies you need to update your test doubles, and probably your code to take into account the service contract change.

**These tests need not be run as part of your regular deployment pipeline.** Your regular pipeline is based on the rhythm of changes to your code, but these tests need to be based on the rhythm of changes to the external service. Often running just **once a day** is plenty. [ref](https://martinfowler.com/bliki/ContractTest.html)

Actions:
* periodically run a separate set of contract tests
* setup communication channel with external service (important)
* trigger a task to get things consistent when test cases fail

### Consumer-Driven Contracts:
To reduce the chances of unexpected breaks in contracts, it's useful to move to a Consumer Driven Contracts approach. You can facilitate this by letting the supplier team have copies of your contract tests so they can run them as part of their build pipeline.

Ideally, the contract test suites written by each consuming team are packaged and runnable in the build pipelines for the producing services. In this way, the maintainers of the producing service know the impact of their changes on their consumers. [ref](https://martinfowler.com/articles/microservice-testing/#testing-contract-introduction)

The sum of all consumer contract tests defines the overall service contract

### Tools to aid in writing contract tests
* [Pact](https://github.com/realestate-com-au/pact) - Active
[pact-jvm](https://github.com/DiUS/pact-jvm) -Active : JVM implementation of the consumer driven contract library [pact](https://github.com/pact-foundation/pact-specification).

* [Pacto](https://github.com/thoughtworks/pacto) - Inactive
* [Janus](https://github.com/gga/janus) - Inactive

we want to point out that consumer-driven contract testing is a technique and an attitude that requires no special tool to implement. We love frameworks like Pact because they make proper contract tests easier to implement in certain contexts. But we have noticed a tendency for teams to focus on the framework rather than on the general practice. Writing Pact tests is not a guarantee that you are creating consumer-driven contracts; likewise, in many situations you should be creating good consumer-driven contracts even where no pre-built testing tool exists. [ref](https://www.thoughtworks.com/radar/techniques/consumer-driven-contract-testing)

### Unit Test, Integration Test, Component Test, Contract Test, and End-to-End Test
[ref](https://martinfowler.com/articles/microservice-testing/#testing-unit-introduction)

* A unit test exercises the smallest piece of testable software in the application to determine whether it behaves as expected. 
* An integration test verifies the communication paths and interactions between components to detect interface defects.
* A component test limits the scope of the exercised software to a portion of the system under test, manipulating the system through internal code interfaces and using test doubles to isolate the code under test from other components.
* An integration contract test is a test at the boundary of an external service verifying that it meets the contract expected by a consuming service.
* An end-to-end test verifies that a system meets external requirements and achieves its goals, testing the entire system, from end to end. 
![summary of test methods](https://github.com/jennyzn/contract-test/blob/master/summary%20of%20test%20methods.JPG)[ref](https://martinfowler.com/articles/microservice-testing/#conclusion-summary)
![testing strategies ](https://github.com/jennyzn/contract-test/blob/master/image.png)
[ref](https://martinfowler.com/articles/microservice-testing/#testing-progress-3)

**Microservice architectures provide more options for where and how to test.**[ref](https://martinfowler.com/articles/microservice-testing/#conclusion-options)

By breaking a system up into small well-defined services, additional boundaries are exposed that were previously hidden. These boundaries provide opportunities and flexibility in terms of the type and level of testing that can be employed.

**The test pyramid helps us to maintain a balance between the different types of test** [ref](https://martinfowler.com/articles/microservice-testing/#conclusion-test-pyramid)

![test pyramid](https://github.com/jennyzn/contract-test/blob/master/test%20pyramid.JPG)
### Contract Tests vs Functional Tests:
This section answers questions:

* what's the difference between Contract Tests and Functional Tests?
* How to write contract test cases?
* How many negative cases should be written?

[_ref_](https://docs.pact.io/consumer/contract_tests_not_functional_tests)

Contract tests focus on the messages that flow between a consumer and provider, while functional tests also ensure that the correct side effects have occurred. For example, imagine an endpoint for a collection of /orders that accepts a POST request to create a new order. A contract test would ensure that the consumer and provider had a shared and accurate understanding of the request and response required to create an order, while a functional test for the provider would ensure that when a given request was made, that an Order with the correct attributes was actually persisted to the underlying datastore. A contract test does not check for side effects.

A more subtle distinction is required when it comes to contract testing interactions that don't have side effects, like validation error responses.

Imagine that we have a simple User Service that allows Consumers to register new users, typically with a POST request containing the details of the created user in the body.
A simple happy-path scenario for that interaction might look like:

```
Given "there is no user called Mary"
When "creating a user with username Mary"
  POST /users { "username": "mary", email: "...", ... }
Then
  Expected Response is 200 OK
```

Sticking to happy-paths is a risk of missing different response codes and potentially having the consumer misunderstand the way the provider behaves. So, let's look at a failure scenario:

```
Given "there is already a user called Mary"
When "creating a user with username Mary"
  POST /users { "username": "mary", email: "...", ... }
Then
  Expected Response is 409 Conflict
```

So far so good, we're covering a new behaviour, with a different response code.

Now we've been talking to the Team managing the User Service and they tell us that username have a maximum length of 20 characters, also they only allow letters in the username and a blank username is obviously not valid. Maybe that's something we should add in our contract?

This is where we get on the slippery slope... it's very tempting to now add 3 scenarios to our contract, something like:

```
When "creating a user with a blank username"
  POST /users { "username": "", email: "...", ... }
Then
  Expected Response is 400 Bad Request
  Expected Response body is { "error": "username cannot be blank" }
```

```
When "creating a user with a username with 21 characters"
  POST /users { "username": "thisisalooongusername", email: "...", ... }
Then
  Expected Response is 400 Bad Request
  Expected Response body is { "error": "username cannot be more than 20 characters" }
```

```
When "creating a user with a username containing numbers"
  POST /users { "username": "us3rn4me", email: "...", ... }
Then
  Expected Response is 400 Bad Request
  Expected Response body is { "error": "username can only contain letters" }
```

We've gone past the contract testing at this point, we're actually testing that the User Service implements the validation rules correctly: this is functional testing, and it should be covered by the User Service in its own codebase.

What is the harm in this... more testing is good, right? The issue here is that these scenarios are going too far and create an unnecessarily tight contract - what if the User Service Team decides that actually 20 characters is too restrictive for username and increases it to 50 characters? What if now numbers are allowed in the username? Any Consumer should be unaffected by any of these changes, unfortunately the Users Service will break our Pact just by loosening the validation rules. These are not breaking changes, but by over-specifying our scenarios we are stopping the User Service Team from implementing them.

So let's go back to our scenarios and instead choose just one simple example to test the way the User Service reacts to bad input:
```
When "creating a user with an invalid username"
  POST /users { "username": "bad_username_that_breaks_some_rule_that_you_are_fairly_confident_will_not_change", ... }
Then
  Response is 400 Bad Request
  Response body is { "error": "<any string>" }
```

Subtle, but so much more flexible! Now the User Service Team can change (most) of their validation rules without breaking the Pact we give them... we don't really care about each individual business rule, we only care that if we send something wrong, then we understand the way the User Service responds to us.

When writing a test for an interaction, ask yourself what you are trying to cover. Contracts should be about catching:

* bugs in the consumer
* misunderstanding from the consumer about end-points or payload
* breaking changes by the provider on end-points or payload

In short, your scenarios should not dig into the business logic of the Provider but should stick with verifying that Consumer and Provider have a shared understanding of what requests and responses will be. In our example of validation, write scenarios about how the validation fails, not why the validation fails.

### Get started with JVM Pact
https://github.com/DiUS/pact-workshop-jvm
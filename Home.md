# Cucumber-puppeteer Hackathon

## MVP goal feature 1

```cucumber
Feature: Purecloud Login
As a product manager
I want users to be authenticated before using the product
So that only registered users have access

Scenario: User logs in
Given I navigate to "apps.mypurecloud.com"
When I type "myuser" into "#email"
And I type "mypassword" into "#password"
And I click "#btn-login"
Then "available" is contained in the class of the element with selector "entity-mini-card-container"
```

### Sample regex

```javascript
/^I navigate to \"([^\"]*)\"$/
/^I type \"([^\"]*)\" into \"([^\"]*)\"$/
/^I click \"([^\"]*)\"$/
/^\"([^\"]*)\" is contained in the class of the element with selector \"([^\"]*)\"$/
```

## MVP goal feature 2

```cucumber
Feature: Agent makes a phone call
As a product manager
I want agents to be able to place phone calls with customers on behalf of a queue
So that agents can contact a customer

Given I am an agent on queue
When I call a "customer" at "555-5555" on behalf of my queue
Then my call is connected with the "customer" at "555-5555"
```

### Sample regex

```javascript
/^I am an agent on queue$/
/^I call a \"(customer|agent)\" at \"([^\"]*)\"($| on behalf of my queue$)/
/^then my call is connected with the \"(customer|agent)\" at \"([^\"]*)\"$/
```
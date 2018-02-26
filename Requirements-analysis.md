Everyone was once in a situation when you have to estimate something.
Moreover, some people even starts the conversation with the estimation request.

Sometimes it looks something like this:

> I have an idea about creating a chat-bot with natural language processing and pretty UX. How much would it cost me? And how many days it will take?

The problem is it is almost impossible to tell.
Companies that do it either:

- Have done the exact same thing for the exact same client with the same development team several times in a row
- Lie

We don't want to lie. And our projects are never the same. 
They differ from simple chat-bots to complex logistics automation.
So, we **won't give you any estimates** at all.

Have you ever seen a project that was on time, scope, and budget? 

Here's a funny joke to illustrate the point:

![Joke about software estimation](https://pbs.twimg.com/media/DVSaNwJXUAE0cL4.jpg)


## Finding out what you really need

However we can still help you. 
Let's start from finding out what you really need.

Basically, you will need to answer simple question about:
1. What the product is going to do?
2. Who are the users of this product?
3. What users' problem are we solving by this product?
4. When do you **really** need this product?

This questions will help both you and us to understand what and why we are developing this product.
Of course, it is not so simple. There is even [a special standard](https://standards.ieee.org/findstds/standard/830-1998.html) in the industry to help with this process. 

And there are multiple techniques to do it. 


## How the process looks like



## Deliverables 

You will receive a formalized requirements document. 
It will contain several parts.

### Requirements prioritization

We both know that some requirements are more important that the others.
But we need to know each and why. We use `MoSCow` method to prioritize requirements. 

### User stories

[User stories](https://en.wikipedia.org/wiki/User_story) is a way to specify requirements without wasting much time and resources on the process. User story (in our interpretation) is a valid [`gherkin`](https://github.com/cucumber/cucumber/wiki/Gherkin) file, that will be later used for acceptance testing

Yes, we write requirements that later will be used as tests for the software we build.
In this case it is very hard to misunderstand each other. And you can be sure that the software works and does what you need.

Here's an example of how `gherkin` looks:

```gherkin
Feature: Account Holder withdraws cash

  Scenario: Account has sufficient funds
   Given the account balance is $100
     And the card is valid
     And the machine contains enough money  
    When the Account Holder requests $20
    Then the ATM should dispense $20
     And the account balance should be $80
     And the card should be returned
```


## Price

We will guide you through a process of requirements analysis: 

- within a fixed period of time (10 working days)
- for a fixed price of 300.000 rubles ([click here](http://www.countrycurrencyrates.com/en/convert/RUB/USD/300000) to see the same in US dollars)
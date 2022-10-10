# Primise

## What are Promises?
Promises are objects which are used to perform asynchronous operations. In other words, They are just like placeholders to store a future value (Either a resolved value or a rejected value) that will be returned after some time. Promise Object built with a template of two properties: PromiseState and PromiseResult.

## Importance of Promises:
1. Help us to write trust worthy code.
2. It's used to solve the problems of callbacks like inversion of control and callback hell.
3. They give us the result prompt in three states: 1) Pending 2) Fulfilled 3) Rejected.
4. We can attach function to promise object and retrieve its value unlike callbacks no need to pass the function.
5. Nesting can be done in Promises and with the help of that we can return the values in each individual chain.
6. Improves Code Readability.
7. Better Error Handling.



## How to Create Promise
1. Use a constructor to create a Promise object:  **const myPromise = new Promise();**
2. It takes two parameters, one for success (resolve) and one for fail (reject):
   **const myPromise = new Promise((resolve, reject) => {  **
                     **// condition**
                     **});**
3. Finally, there will be a condition. If the condition is met, the Promise will be resolved, otherwise it will be rejected:
  **      const myPromise = new Promise((resolve, reject) => {  **
            **let condition;  **
            **if(condition is met) {    **
               **resolve('Promise is resolved successfully.');  **
            **} else {    **
               **reject('Promise is rejected');  **
            **}**
        **});**

## How to Consume Promises
**    myPromise.then((message) => { **
       **console.log(message);**
    **}).catch((message) => { **
        **console.log(message);**
    **});**

##  Promise Methods
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-37d50c8b-7fff-3866-aeb2-eaeb99bd9eae"><div dir="ltr" style="margin-left:0pt;" align="left">

Method | Description
-- | --
all(iterable) | Waits for all promises to be resolved or any one to be rejected
allSettled(iterable) | Waits until all promises are either resolved or rejected
any(iterable) | Returns the promise value as soon as any one of the promises isfulfilled
race(iterable) | Wait until any of the promises is resolved or rejected
reject(reason) | Returns a new Promise object that is rejected for the given reason
resolve(value) | Returns a new Promise object that is resolved with the given value
catch() | Appends the rejection handler callback
then() | Appends the resolved handler callback
finally() | Appends a handler to the promise

</div><br /></b>
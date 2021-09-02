## API 

Applications need data and we get that using APIs. In a simple way it's a contract between an information provider and an information user. An API contract is the documentation of the API and it's the place where you declare how your API will behave. The contract is defined by the providers of the service. 

<div align="center">
	<img src="https://miro.medium.com/max/1400/1*s-ujrGQyZszBcSdY3PCybw.png" height="300px"/>
</div>

## Code explanation 

### script.js

First of all, we declare the URL where we are going to make the requests. 

```js
let url = "https://api.artic.edu/api/v1/artworks";
```

The Fetch API provides a JavaScript interface for accessing and manipulating parts of the HTTP pipeline, such as requests and responses.

The simpliest use of `fetch()` takes one argument: the path of the resource you want to fetch. And does not directly return the JSON response body but instead returns a promise that resolves with a Response object. [[1]](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).

JavaScript is single threaded, meaning that two bits of script cannot run at the same time; they have to run one after another. A Promise is an object that represents the eventual completion (or failure) of an asynchronous operation, and its resulting value [[2]](https://www.freecodecamp.org/news/javascript-promises-explained/).

**A Promise exists in one of these states**

* *Pending*: initial state, neither fulfilled nor rejected.
* *Fulfilled*: operation completed successfully.
* *Rejected*: operation failed.

The `.then()` method takes up to two arguments; the first argument is a callback function for the resolved case of the promise, and the second argument is a callback function for the rejected case [[3]](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

 A `.catch()` is really just a `.then()` without a slot for a callback function for the case when the promise is resolved.

```js
fetch(url)
  .then((response) => response.json())
  .then((data) => showData(data.data))
  .catch((error) => console.log(error));
```

`showData()` works as simple like: 

```js
const showData = (data) => {
  // initialize list 
  // iteration through each element of the data object (JSON)
  // get the html element where to insert the generated list
};
```



---

[1] - https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

[2] - https://www.freecodecamp.org/news/javascript-promises-explained/

[3] - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

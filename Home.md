Detailed instructions about the inner workings of fminsearch ES6 module can be found as [notes in the code itself](https://github.com/episphere/fminsearch/blob/main/fminsearch.mjs#L12). Here we'll go through the steps of loading and using the module.

## Loading fminsearch ES6

```javascript
mod = await import(`http://episphere.github.io/fminsearch/fminsearch.mjs`)
```
You'll see that mod includes the [three exports](https://github.com/episphere/fminsearch/blob/main/fminsearch.mjs#L62), fminsearch, logistic and plotly.
```javascript
export{
	fminsearch,
	logistic,
	plotly
}
```
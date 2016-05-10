### Binary to String
```javascript

function binaryAgent(str) {
  var arr = str.split(' ');
  console.log(arr);
  var answer = [];
  
  for(var prop in arr) {
    answer.push(String.fromCharCode(parseInt(arr[prop], 2)));
  }
  
  answer = answer.join('');
  
  console.log(answer);
  return answer;
}

binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111");


```

### Spinal Tap Case

```javascript

function spinalCase(str) {
  // Create a variable for the white space and underscores.
  var regex = /\s+|_+/g;

  // Replace low-upper case to low-space-uppercase
  str = str.replace(/([a-z])([A-Z])/g, '$1 $2');

  // Replace space and underscore with -
  return str.replace(regex, '-').toLowerCase();
}

```
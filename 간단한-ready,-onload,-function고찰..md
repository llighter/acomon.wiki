
##### `  window.onload = function() {`
##### `   	 console.log("AAA1");`
##### `  }`
##### `  function gogogo() {`
##### `  	console.log("BBB1");`
##### `  }`
##### `  $(document).ready(function() {`
##### `      console.log("$(document).ready(function()");`
##### `  });`
##### `  $(document).ready(gogogo());`

***
##### ////////////// output:

##### BBB1
##### $(document).ready(function()
##### AAA1

#### 결론: $(document).ready()> $(document).ready(function() { }) > window.onload 

참고: https://github.com/llighter/acomon/tree/jb_works

##### ps. 종원이형에게) 미안요ㅠㅠㅠ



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

### 결론순서: 
#### 1. $(document).ready() ...
#### 2. $(document).ready(funtion name()...
#### 3. window.onload

#### 참고: https://github.com/llighter/acomon/blob/jb_works/git_proj2/readyOnload.html

##### ps. 종원이형에게) 미안요ㅠㅠㅠ


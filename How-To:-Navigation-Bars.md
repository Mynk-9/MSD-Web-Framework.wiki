# How to...  
### Navigation Bars  
> Navigation bars are most important tools for a user friendly site.  

There are 2 flavors of navigation bars in this Web Framework -  
1. Top Navigation Bar (stays on top)  
2. Left Navigation Bar (stays on left, hidden but toggle-able, stays on top in mobiles)

***

## Top Nav Bar  
Code: `<div class="nav nav-top"></div>`  
  
Sections:  
`<div class="nav nav-top">`  
`<div class="left"><p></p></div>`  
`<div class="center"><p></p></div>`  
`<div class="right"><p></p></div>`  
`</div>`  
  
## Left Nav Bar
Code: `<div class="nav nav-left"></div>`  
  
Sections:  
`<div class="nav nav-left">`  
`<div class="section"><p></p></div>`  
`<div class="section"><p></p></div>`  
`...`  
`</div>`  
  
  
  
_**But if Left Nav is hidden then how to toggle it??**_  
  
Answer: `<button onclick="toggleLeftNav();">Toggle the Left Nav</button>`
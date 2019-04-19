UI Compile Error Fix
===========================
Problem: [Issue1238](https://github.com/thingsboard/thingsboard/issues/1238)  
----------------------
Solve:  
1. edit package.json, fix split.js version to 1.3.5
2. npm update  

Problem: import/unresolved in src/app/widget/lib/flot-widget.js line 26
--------------------------
Solve:  
Install flot.curvedlines manually
```shell
> npm install flot.curvedlines
```   

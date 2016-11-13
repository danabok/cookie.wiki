# About cookie.js

Cookie.js - it's a little framework, which has been created to work with cookie

## How to create new cookie

    //To create new cookie-file you can use
    cookie.add(name, value[, options]);
    //options is an object, in which you can contain in options next configurations: expiries, path, domain, secure 



### Update cookie
    //You can also update cookie with
    cookie.add(name, newValue[, newOptions]);

## How to remove cookie

    //To remove cookie, you can use
    cookie.remove(name);
    
## How to get cookie-value

    //To get cookie-value you can use
    cookie.get(name);
    //but its only work with cookie, which has been added with cookie.add();



    






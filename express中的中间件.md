## 使用中间件

> Express是一个自身功能极简，完全由路由和中间件构成的web开发框架：**从本质上讲，一个express应用就是在调用各种中间件**

### 中间件概述
**中间件（Middleware）是一个函数**，可以访问请求对象（req），响应对象（res），以及web应用中出去请求-响应循环流程中的中间件，一般被命名为next的变量。
中间件的功能包括：
1. 执行任何代码
2. 修改请求和响应对象
3. 终结请求-响应循环
4. 调用堆栈中的下一个中间件
**如果当一前中间件没有结束请求响应循环，则必须调用next()方法将控制权交个下一个中间件，否则请求就会挂起。**

## 应用级中间件
应用级中间件绑定到 app对象，使用app.use()和app.METHOD(),其中，METHO是需要处理的HTTP请求的方法。如GET,POST,PUT等，全部小写：
```javascript
var app = express();

// 没有挂载路径的中间件，应用的每个请求都会执行该中间件
app.use(function(req,res,next){
   console.log('Hello, Middleware');
   next();
});

// 挂载至 /user/:id的中间件，任何指向/user/:id的请求都会执行它
app.use('user/:id',function(req,res,next){
    console.log('Request Type:',req.method);
    next();
});

// 路由和句柄函数（中间件系统），处理指向 /user/:id的GET请求
app.get('/user/:id',function(req,res,next){
    res.send('USER');
});
```
在一个挂载点装载一组中间件：
```javascript
// 一个中间件栈，对任何指向 /user/:id 的HTTP请求打印出相关信息
app.use('/user/:id',function(req,res,next){
  console.log('Request URL:',req.originaUrl);
  next();
}, function(req,res,next){
    console.log('Request Type:',req.method);
    next();
});
```
## 路由层中间件
路由层中间件的工作方式与应用层中间件基本一样，差异之处只是它绑定在路由实例express.Router()上
```javascript
var router = express.Router();
```
### 使用方式
1. router.use()
2. router.METHOD()(即HTTP的get，post,put,delete等方法)
```javascript
var app = express();
var router = express.Router();

// a middleware function with no mount path. This code is executed for every request to the router.
router.use(function(req, res, next){
  console.log('Time:',Date.now());
});
// a middleware sub-stack shows request info for any type of HTTP request to the /user/:id path
router.use('/user/:id',function(req, res, next){
  console.log('Request URL:',req.originalUrl);
  next();
},function(req, res, next){
  console.log('Request Type:',req.method);
  next();
});
// a middleware sub-stack that handles GET requests to the /user/:id path
router .get('/user/:id',function(req, res, next){
  console.log(req.params.id);
  if(req.params.id == 0){
     next('route');
  }else{
     next();
  }
  res.render('regular')
});
// handle for the /use/:id path,which renders a special page.
router.get('/user/:id',function(req, res,next){
  console.log(req.params.id);
  req.render('special');
});

module.exports = router;
```

## 错误处理中间件
> 错误处理中间件始终采用四个变量，必须提供四个变量来将函数标识为错误处理中间件函数。即使无需next对象，也必须指定该对象以保证特征符的有效性。否则，next对象讲被解释为常规中间件，从而无法处理错误。

```javascript
app.use(function(err, req, res, next){
  console.error(err.stack);
  res.status(500).send('something broke');
});
```
## 内置中间件
自V4.x起，Express不再依赖Connect.除express.static外，先前Express随附的所有中间函数现在以单独模块的形式提供。





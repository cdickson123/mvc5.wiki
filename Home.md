Welcome to the mvc5 wiki!

# Introduction

Do you wanted to be a productive web developer? Are you new to web development? This article is for you. **End of this article you will find how interesting and easy to develop a web application. You will get a sufficient knowledge in designing and develop an MVC application. **

In any technology evolution is continuous process. Starting from machine language, the process continues. What is exiting is, The development effort, time to learn, the quality keeps on improving. One impression message for new web developers! Little effort ( around 20 hours) in MVC 5 could make a web developer to a Expert developer. Let's start the Journey!

What will you learn?
* MVC
* MVC 5
* Identity
* Container
* Dependency Injection
* Web API 2
* Katana
* OWIN

Pre requisites

Visual Studio 2015 RC

Why should I learn MVC?

Who should learn?


ActionFilters

An action filter is an attribute that you can apply to a controller action -- or an entire controller -- that modifies the way in which the action is executed. The ASP.NET MVC framework includes several action filters:



ActionResults
Action methods typically return a result that is known as an action result. The ActionResult class is the base class for all action results. You decide which type of action result to return based on the task that the action method is performing. 

A common action result is obtained by calling the View method, which returns an instance of the ViewResult class. The ViewResult derives from ActionResult. In that case, the return type of the action method is ActionResult, but an instance of the ViewResult class is returned, as shown below.

ActionResult Subtypes
•
ViewResult - Renders a specifed view to the response stream

•
PartialViewResult - Renders a specifed partial view to the response stream

•
EmptyResult - An empty response is returned

•
RedirectResult - Performs an HTTP redirection to a specifed URL

•
RedirectToRouteResult - Performs an HTTP redirection to a URL that is determined by the routing engine, based on given route data

•
JsonResult - Serializes a given ViewData object to JSON format

•
JavaScriptResult - Returns a piece of JavaScript code that can be executed on the client

•
ContentResult - Writes content to the response stream without requiring a view

•
FileContentResult - Returns a file to the client

•
FileStreamResult - Returns a file to the client, which is provided by a Stream

•
FilePathResult - Returns a file to the client








Darker.Unity3d.Common
=============

This library is a collection of common scripts, extensions and services I have found myself needing in any unity project.

For the most part it is comprised of simple [Extension Methods]() to expand the functionality of unity types and a number of [Services]() that wrap the unity standard functionality. The reason for this is so that these services can be mocked or libraries providing those services can be replaced at a later date without vendor locking yourself into certain implementations or having to root through your scripts and remove namespace references and change the implementations.

Some of the common services you might want to wrap would be:

 * [Time](wiki/TimeService)
 * [Input](wiki/InputService)

Feel free to peruse and have a look, as per the [License](repo/blob/master/LICENSE.MD) you are free to use this code as you see fit. I'd appreciate an email if you use it though, it is always nice to know your code helped someone out. Give me a shout over on [JasonStoreyIreland@gmail.com](mailto:JasonStoreyIreland@gmail.com). 

If you would like to contribute, take a look at the [guidelines](repo/blob/master/CONTRIBUTING.md).

Enjoy,

Jason.
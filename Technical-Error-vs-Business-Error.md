---
title: "Technical Error vs Business Error"
date: 2022-01-29T10:36:00+02:00
tags: ["C#"]
categories: ["programing"]
---

# Context

I've got several discussion about Exceptions handling in C# micro-services.

Most developers have the tendency to distinguish between "Technical Error" and "Business Error" so they started to create things like "TechnicalErrorException", or "BusinessErrorException". Here are some common reason:

1) They think that the consumers (or users) of their micro-service would be interested and handle them differently. For example: If users got a "Technical error" then consumer can directly ask for technical support or else if it was a normal Business error then they should not bother with the technical support..

2) as the developer of the micro-service, we interested more in the "technical error" and want to monitor this kind of error more than normal business error. If a technical error pop up in the monitoring system so it concern the developers.

My opinion about this mater is that "**Don"t bother**"

1. Things like "TechnicalErrorException" or "BusinessErrorException" are meaningless. If your micro-service throw an Exception and you catch it then re-throw the TechnicalErrorException. Why? did you see that it is meaningless?

2. The fact that you captured the real error then via some kind of rule you transformed it to TechnicalErrorException or BusinessErrorException => the transformation rule IS a Business Logic, by changing the rule you changed the behavior of the application.

3) in the point view of consumer: when they send request to your micro-service and got an error, then consumer don't care if it were Technical Error or Business Error, as long as the error information is clear enough! Sometime the consumer might want to know if they should retry the request or not. Consumer won't really bother with Technical or BusinessError









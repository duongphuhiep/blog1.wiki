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

2) as the developer of the micro-service, they interested more in the "technical error" and want to monitor this kind of error more than normal business error. If a technical error pop up in the monitoring system so it concern the developers.

My opinion about this mater is that "Don"t bother, it is useless", things like "TechnicalErrorException" or "BusinessErrorException" are meaningless.

* in the point view of consumer: when they send request to your micro-service and got an error.
- 
- for most case consumer don't care if it was a TechnicalErrorException or a BusinessErrorException. Because there was no di
- If your micro-service throw an Exception then catch it then this exception present a Business Error. Why?
- 








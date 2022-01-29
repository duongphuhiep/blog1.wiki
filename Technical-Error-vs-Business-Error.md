---
title: "Technical Error vs Business Error"
date: 2022-01-29T10:36:00+02:00
tags: ["C#"]
categories: ["programing"]
---

# Context

I've got several discussion about Exceptions handling in C# micro-services.

Most of developer has the tendency to diffrenciate between "Technical Error" and "Business Error" so they started to create things like "TechnicalErrorException", or "BusinessErrorException". Here are some common reason:

1) Most of time they expected that the consumers (or users) of their micro-service know how to distinguish between "Technical error" and "Business error", and handle them differently. For example: If users got a "Technical error" then they can directly ask for technical support. If users got a normal Business error they should not bother the technical support

2) as the developer of the micro-service, they interested more in the "technical error" and want to monitor this kind of error more than normal business error

My opinion about this mater is that "Don"t bother, it is useless", things like "TechnicalErrorException" or "BusinessErrorException" are meaningless.
- If your micro-service throw an Exception then catch it then this exception present a Business Error. Why?








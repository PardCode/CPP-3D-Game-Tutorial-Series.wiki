# Frequently Asked Questions
# Table of Contents
* [Introduction](#introduction)
* [FAQ](#faq)
  * [How to solve the error: a value of type "const char*" cannot be assigned to an entity of type "LPCWSTR"](#how-to-solve-the-error-a-value-of-type-const-char-cannot-be-assigned-to-an-entity-of-type-lpcwstr)

# Introduction
In this document you can find the questions made frequently in the comments section of the various Youtube Video Tutorials and in the #questions and #ideas-and-suggestions Discord Channels of C++ 3D Game Tutorial Series
# FAQ
## How to solve the error: a value of type "const char*" cannot be assigned to an entity of type "LPCWSTR"?</br>
`To solve this kind of error you've to put L in front of your srings, like "My Window Class" --> L"My Window Class" </br>`
`LPCWSTR is the same of wchar_t*, that is a pointer to a string of UNICODE characters, and so, to use UNICODE strings, </br>`
`you have to append L at the begin of the string.</br>`
`This because probably UNICODE character set is settled  in the project properties.</br> `
`If you want to set your favourite character set, in Visual Studio go to Project, Properties,</br> `
`and in Common Properties/General under the tab Project Defaults there is a property called Character Set,</br>`
`here you can choose your favourite one.</br>`
`However UNICODE character set is recommended.</br>`
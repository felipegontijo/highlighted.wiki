# HighlightED - Your Knowledge Bank
# Software Design Specification
Author: Felipe Demartini Gontijo <br>
Date of last update: February 13, 2020

## Overview
HighlightED is a web application that allows its users to store information from the World Wide Web in their accounts. It is made of two parts: the web application and the browser extension. Both communicate with each other, exchanging information and performing their own tasks. The HighlightED Extension is a necessary browser extension that listens for user selections on a given web page, offering a save functionality. This functionality stores the selection into the user's account. The user is able to see all of the information they have saved in their account in the web application. <br><br>
This web application was idealized to allow a given user the option to efficiently and seamlessly save informing, interesting, or amusing fragments of text they find in a given web page. This alternative is quicker, easier and more practical than taking notes with pen and paper or bookmarking the web page. The ease of retrieval of saved information also further enhances the practicality of this solution.<br><br>
Each fragment of text saved is called a _Highlight_ and is available in the user's account, i.e. in their _Notebook_. Each web page the user saves from has its own _Web Note_. Notes can contain descriptive _Hashtags_ for theme-based access. The user can create a new theme-based Note for an existing Hashtag, which compiles all Notes with that Hashtag into a new _Theme Note_.

## Context
It is fairly common for our society nowadays to spend a big part, if not most part, of our time interacting with technology. Although there are many ways one can interact with technology, the most common ways to do so today are through a computer or laptop, a smartphone or tablet, and a television. Even reading a book can be done through technology. Therefore, the usage of tools like paper and pencil aren't as common as they used to be. Looking for practicality, many of us tend to use technology for as many tasks as possible, because there is where almost every information we either consume or produce lives in. <br><br>
There is a problem, however. Although we reach for information in technology almost all the time, the way in which we retain and save that information is somewhat flawed. Typing in your laptop while listening to a speaker in a conference is fine, almost optimal. When browsing in the web, however, it can get painful. The activity of reading and writing at the same time, within two different softwares - browser to read from, and some note-taking application to write to, is everything but practical. Neither is the usual copy and paste - for it still requires an amount of effort from the user which may exceed the time they have for the task. What happens then is one of two things. The person decides to reach back for tools of the past, e.g. pen and paper; which causes an immense loss of productivity and practicality, because of the inefficiency of the writing and storage methods. The other possibility is the person decides she will be able to remember about this important information, inspiring quote, or fun fact without saving it somewhere other than her mind. And we all know how this one plays out. <br><br>
HighlightED comes to solve this issue. With a seamless experience of highlighting text on the web and using the extension to save it to their account, the user can rest assured the information he thought worth saving is going to be where he expects it to be. A simple login in the web app reveals all his notes, organized based on themes or websites visited. The statement, "It's true, I read about it somewhere..." will never again be necessary. HighlightED makes it easy for the user to access the website he obtained his information from. <br><br>
It is acknowledged, however, that similar tools already exist - "web clippers" are offered from many different companies, like Evernote and Microsoft (OneNote). The goal of this project is not to compete with those products, but rather to provide an open-source solution that isn't catered to a specific note-taking application. The freedom of the user is the highest priority. Moreover, the goal is not to save a screenshot of the page, or of parts of it. We think that actually causes more impracticality, rather than providing a solution. HighlightED saves what the user wants saved - and nothing else.<br><br>

## Goals
HighlightED provides storage for the user's most precious and important data: information. Regardless of its nature; from powerful knowledge and inspiring quotes to unusual discoveries and funny stories. The practicality of this solution takes a heavy weight off the user's shoulders, who can keep on being productive and acquiring more information while resting assured his information will be saved, rather than lost.<br><br>
The first goal of the HighlightED project is thus to allow the user to efficiently, effectively and seamlessly capture and store pieces of information they find worth saving into their accounts. To achieve this goal, the user will have to be comfortable using a computer and a web browser. This tool does not aim to introduce or teach the user on this aspects, and assumes that, by downloading the extension and creating an account, the user is already able to navigate through the Internet. Rather, HighlightED's focus is on providing an easy way for saving information from the Internet. For such, the user needs to understand and be able to interact with technology in a basic way. The software employs principles of usability to enhance user experience and make it as intuitive as possible, demanding little from the user.<br><br>
This software aims to bring usefulness and value to the user. This software is successful only and solely if its users find it to have improved their lives and enhanced their daily affairs. Similarly, if the software introduces another layer of complexity and hardship in the user's life, the software is then unsuccessful.<br><br>
Another indication of success stems from the relationship between the user saving and retrieving the information. This software is aimed at making it easier for the user not only to save information he cares about, but also to come back at it afterwards. This metric isn't very deterministic, however, since each person may have a different time frame to which they like to review information. Likewise, different people have different memories and minds, and that greatly impacts the time to which one may decide to be optimal to come back at saved information. However, the goal is not to make the user come back to the information more frequently, but rather to make this process easier - whenever the user may want to do it.<br><br>
Moreover, this software aims to be an open source project. The users can contribute to the project, fixing or adding features of interest. Instead of seeking to be a deterministic solution, which by decision of the original creator all things must stem, HighlightED looks to solve real life problems, and firmly believes in the power of the user community of discerning the right direction for the project. It is not rare to see products being used in ways their creators had never considered, and being open for change and feedback is one of HighlightED's priorities.<br><br>
It is not necessary for a user to be able to contribute to enjoy all of what HighlightED has to offer. On the contrary. There are, however, some basic requirements a user has to satisfy to have a successful experience:
* Have an Internet connection;
* Have Chrome downloaded and installed. The initial release will be aimed at Chrome, but there is a goal of expanding compatibility to other popular browsers thereafter;
* Possess basic knowledge of technology and of how to use it;
* Be able to browse in the Internet with little to no external assistance;
* Download the HighlightED browser extension and accept the necessary permissions;
* Create an account in the HighlightED web application;
* Learn the basic functionality of saving highlighted text to their accounts. The application looks to be straight-forward and simple, making it easy to learn its functionalities; but learning is required nonetheless.

## Proposed Solution
Provide an easy way to save desired text from the Internet.<br><br>
From the user's perspective:
* The user highlights a fragment of text on a webpage
* [if user not logged in] A login request is prompted and the user logs in
* An alert pops, warning that the selection has been saved to the user's account
* This highlight, along with all the previous highlights, can be accessed in the HighlightED Web App<br>

From the application's perspective:
* Text is highlighted on a webpage
* Capture selection
* Check to see if user is logged in; request login if not
* Send selection to the server
* Receive selection and store in user's account in the Database
* Update User Interface with the new selection
* Alert user his selection has been saved successfully in the application<br>

### Technical Architecture
The application has two parts:
* Browser extension
* Web application

The browser extension bridges the user with the web application. It listens for user selections and sends them over to the web application, which is made up of:
* Front end, built with the Angular framework:
  * Home Page: with information about the application and options for logging in.
  * Login Page: for the user to login into the application.
  * User Page: where the user's saved highlights are displayed.
* Back end, built with Node.js and the Express framework, and MongoDB for the database.
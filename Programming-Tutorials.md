## Introduction
First of all, I would like to thank you for reading this tutorial.

My online username is sekjun9878. I develop and author for the PocketMine-MP project. I also am a high school student with a great ambition. My programming knowledge is not perfect. Its average for a 16 year old. But I know enough to teach people how to begin programming. If you are looking for a guy that knows everything and want to learn from the best, I suggest you  pay a decent amount of money and learn from a professional. But if you just want to start out, this guide is going to be perfect for you!

In this tutorial, I am going to teach you everything you need to know to plan, program and publish a PocketMine-MP Plugin.

Before you can make a program that does anything from giving a player an item in PocketMine-MP to a complicated social program such as facebook, you need to know what programming is, the interlingual basics of programming, and the basics behind all business and leadership.

Programming is not complicated. Don't believe those hardcore hacking movies making programming look like only 6 people in the world can do it. If you can type on a keyboard, and you have an eye to read this tutorial, then you can get programming in less than 2 hours!

Before we start, If you do not know how to use google, then I suggest you go learn how to google first. This is no joke. If you do not know how to use Google, you are like a fish in a pond. You will not be able to advance further than what I teach you in this tutorial. Whenever you run into a problem you can't solve, the first thing you should do is Google. There is a lot of chance that someone else has already run in to your problem years ago which means you can just look up the problem and there will be solutions just waiting for you to use. I will not be responding to every single email asking me "What is the problem in this code?". Therefore, if you can't be bothered to search anything on Google, this tutorial is not for you. 

In this tutorial, we are focusing on programming plugins for PocketMine-MP. And for that reason, we are going to use PHP as our learning language. But if you learn the basics I tell you here, you will be able to learn other languages in less than half the time you spent on learning your first language.

First, unlike every other (the maxinum size of unsigned long long OR if you are that insane, googolplex) number of books that teach you about programming, we are NOT going to start with a simple "Hello world!" program. Yes you heard that correctly. We are going straight into the heart of programming so you can learn programming from inside out.
I am going to teach you not only how to program, but how to plan, advertise, maintain and basically all there is to programming AND business.
I will give you instructions and you are going to apply that to your own ideas. So this guide is probably more suited to those who have an idea but do not know how to program. If you want to just learn how to program, you will be better off finding another guide than wasting time with this.

THIS GUIDE IS DESIGNED TO TEACH PEOPLE HOW TO PROGRAM POCKETMINE PLUGINS. IT WAS NOT DESIGNED TO TEACH PEOPLE THAT ARE NOT GOING TO BE MAKING STANDALONE PROGRAMS. THIS GUIDE USES CUSTOM APIS FOR POCKETMINE THAT CANNOT BE APPLIED TO STANDALONE PROGRAMMING. IF YOU WILL NOT BE PROGRAMMING PLUGINS FOR POCKETMINE, THEN LEAVE NOW. THIS GUIDE WILL NOT HELP YOU.

This tutorial will be made up of chapters. Each chapter explaining different aspects of programming.
This list is subject to editing at any time without prior notice.

1. Prologue. Guess what you are reading right now.
2. Planning. Putting your ideas into detail.
3. Setting up your workspace.
4. What is Git?
5. Programming basics
6. PHP basics
7. Introduction to PocketMine API
8. Basic PocketMine API
9. Intermediate PocketMine API
10. Advanced PocketMine API
11. --More to come--

I know that breaking the "What is programming?" barrier is hard. I have experienced it before. I wanted to do cool stuff with computer but I didn't know where to start. I was lucky. My uncle was a computer programmer and he told me to start with C. He lent me a book, and helped me when I got stuck with a problem. Now I am here to help you break that barrier, and help you when you have a problem. I have written this guide to help you make your ideas come to life. If you have the will, the ambition, and the idea that fuels you, then you are ready to continue on with this tutorial.

## Planning
This chapter is going to be about planning your new plugin. Before you can start coding plugins, you need to have a solid plan to follow. Personally, many of my projects failed because I failed to make a plan before I started programming.

The advantages of making a plan before programming are:
* More efficient time management
* Your project will not get stuck and trashed in mid-development.  This happens a lot more than you think and having a project that is half complete is just a complete waste of time.
* The structure and functions of your plugin will not change during and after development which could help in: Less bugs, cleaner and more understandable code, and modular programming.
Like any other plan, writing, or article, your plan should always start with the name of your plugin. Write down a good name because you will be using this name when you set up your workspace.

Your next step should be to write the purpose of the plugin. For example, a world edit plugin has a purpose of “Changing the terrain of the world to allow players to build easily”. The purpose should always contain how the plugin will be beneficial to servers and/or players. If you can’t think of any benefits of using your plugin, go back to the thinking stage.

Next, list the inputs and the outputs of the plugin. For example, <command A> will result in <action A> happening which will lead to <action B> happening. Or <block> being broken will result in <action C>. This way you don’t have to make stuff up on-the-go. These IOs should always meet the ‘purpose’ of your plugin you have written above(A world editor plugin should not have functions such as exploding arrows).

Then, (If you have a team with multiple team members), organise your team. Assign who works on what part. Make a proper ranking system. One system I recommend using is a voting system where everybody have the same rights including the owner and every decision is made through a vote. Also make sure your team members do not ‘intrude’ into each other’s ‘territory’. Try to avoid conflicts in all cases. I will stop here since this tutorial is not about leadership, but you should find plenty of those on Google.

Add bits and pieces to this BASIC outline what you need to add. For example add third party libraries you are going to use.

Everything here is just recommendation. I cannot tell you what kind of plan you will need since all plugins have a different structure, audience, function and purpose. However, the above should apply to most cases if not all. 

The most important thing here that all of you should follow regardless of your plugin, is that you must ALWAYS have an outline of your plugin. Try to make all decisions and details before you go into development. Avoid making up stuff on-the-go as much as possible. Organise everything. Communicate with your team members. Be the leader.

It is true that some people prefer making stuff on-the-go and actually have an improved productivity this way. If you are that kind of person, go ahead with your own method. But it is always a good idea to have a basic outline of your plugin.

Now that you have a plan, you are ready to set up your workbench and start hammering bits and pieces. Go to the next chapter.







--
If you have any questions, spotted typos, have ideas, or just want to thank me, please email sekjun9878@gmail.com. Feel free, I do not dislike getting emails from strangers and I will try my best to reply to you.

Credits:
shoghicp for making the PocketMine-MP plugin and server framework

Copyright sekjun9878 @ sekjun9878.info All rights reserved. Under Creative Commons License(BY NC ND) creativecommons.org.
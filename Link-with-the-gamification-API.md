Our Stack-Underflow website is linked to the gamification API called "Underification". 

# How it works

## Main principle

We "just" (understand with time and tears) use the openapi generator plugin for maven to generate an HTTP client from the Underification API specifications. These specs are retrieved from an URL, that's why the gamification engine have to be running at compile time, as said in the readme. Then we can use the generated sources to execute all the requests we need on the gamification API.

## Registration

We provide an initialization script to register the Stack-Underflow application (see readme). This script mainly is a succession of curl calls to register all the above described entities in the Underification engine.

## Code integration

Two things needed here.

First, an EJB to load the API token and URL at startup (`./src/main/java/underflowers/stackunderflow/application/initialization/InitializationService.java`).


Second, the use of the right generated controller when interacting with the gamification API, since there is one for each endpoint. Example:

```
// Retrieving the leaderboard for the "Activity" scale
PointScaleApiControllerApi pointScaleApiControllerApi = new PointScaleApiControllerApi();
List<LeaderBoardEntry> activityLeaderboardRaw = pointScaleApiControllerApi.getLeaderBoard("Activity", 20);
```

# Entities

All these entities are created once using the initialization script.

## Point scales


|Name|Description|
|:-:|:-|
|Activity| Quantitative measure of the user's activity|
|Reputation| Qualitative measure of the user's activity|

## Badges

Badges can stack to the infinity and beyond. I.e. you can have as many badges of each type as you deserve.

|Name|Description|
|:-:|:-|
|Newbie| The user registered on the application|
|Awesome question| The user asked a great question|
|Nice guy| The user answered a question|
|Eejit| The user asked a bad question|
|ARM| The user asked a question related to the ARM assembly language|
|C++| The user asked a question related to the C++ programming language|
|Java| The user asked a question related to the Java programming language|
|Javascript| The user asked a question related to the Javascript programming language|
|Python| The user asked a question related to the Python programming language|
|Rust| The user asked a question related to the Rust programming language|
|x86-64| The user asked a question related to the x86-64 assembly language|


## Rules

|Name|Badge|Activity points|Reputation points|Condition|
|:-:|:-:|:-:|:-:|:-|
|newUser|Newbie|||Register|
|voted||1||Vote on a message|
|upVoted|||1|A message has been upvoted|
|downVoted|||-2|A message has been downvoted|
|askedQuestion||5||Post a question|
|greatQuestion|Awesome question|||A question reached a 10 score|
|badQuestion|Eejit|||A question reached a -5 score|
|answeredQuestion|Nice guy|5||Post an answer|
|commented||2||Post a comment|
|arm|ARM||| Post a question mentioning "arm" in title|
|cpp|C++||| Post a question mentioning "c++" in title|
|java|Java||| Post a question mentioning "java" in title|
|javascript|Javascript||| Post a question mentioning "javascript" in title|
|python|Python||| Post a question mentioning "python" in title|
|rust|Rust||| Post a question mentioning "rust" in title|
|x86|x86-64||| Post a question mentioning "x86" in title|



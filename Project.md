
Problem Statement: It can be difficult to know what news is credible and what is not when you get all of your news from one place. I would like to create a news website with social features using the News API (https://newsapi.org). 

Domain Objects:
-	News stories: stories from different sources
o	Can share authors
o	Can share sources
-	Categories of news stories: stories about politics, science, technology, the world, and the environment
o	Have many stories
o	Can be ‘similar’ to other categories
-	News sources: CNN, BBC, etc.
o	News sources have many stories
o	Have many categories
Human Users:
-	Standard Users (people who just want to read the news)
o	Goals
	Find news outside of what they would usually read
	Save articles for later reading
	Read articles
o	Relations with other users
	Share @ other users
	Follow other users
o	Relations with domain objects
	Like posts
	Share news stories
-	News people (people who want their news to be read)
o	Goals
	Publish articles exclusively on the website
	Tag articles so they can be more easily found
	Get their news out to people 
o	Relations with other users
	Share @ other users
	Follow other users
o	Relations with domain objects
	Share posts
	Like posts
-	Community News People (people from local communities who want their news to be read locally) 
o	Goals
	Publish articles exclusively on the website
	Tag articles so they can be more easily found
	Get their news out to people 
o	Relations with other users:
	Follow users
	Share posts to specific users
o	Relations with domain objects
	Share posts 
	Like posts


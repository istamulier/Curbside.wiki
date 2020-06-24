Welcome to the Curbside wiki!

Users


Stories



Replies


Claps

{entities: {
	Stories: {
		1: {
			Id: 1
			Title: “Y’all Better Listen Up: Christopher 			Street Gay Liberation, 1973”
		Body: “In 1973, LGBTQ activist Sylvia Rivera jumped 				onstage and commandeered the microphone during the 				Christopher Street Liberation Day Rally in New York 				City, to advocate for services for unhoused queer and 				trans people.” 
		Author_Id: 1 
Created_at: 6271973
Updated_at: 6272002 }
}
Replies:  {
1: { id: 1 
user_id: 1 
story_id: 1 
title: “come to STAR house”
body: “Hi, OP here and if you want to learn more come to STAR House on 12th st!”
created_at: 6281973
updated_at: 6282002} 
}  
Claps: {
1: { id: 1
user_id: 1
story_id: 1 
created_at: 6281973
updated_at: 6282002 

users: {
1: {
Id: 1
Name: ‘Sylvia Rivera’
Email: s.rivera@STARHouse.org 
ClappedStories: [1]
AuthoredStories: [1] }}}
ui: { #take out of entities 
    loading: true/false
  },
errors: {
    login: [“Sorry, wrong username or password"],
  },
  session: { currentUserId: 1 }

Curbside components are organized as follows:
Root
App
NavBar
(main component goes here)
Footer
The following routes, defined in App, will render components between NavBar and Footer.
/
Home Page 
/login
SessionForm
/signup
NewSessionForm
/feed
StoriesIndex

/users/:id
ProfileComponent
AuthoredStories
ClappedStories
StoriesIndex
StoryIndexItem
/stories/new
NewStoryForm
/stories/:id
StoryShow
ReplyForm
/stories/:story_Id/edit
EditStoryForm

HTML
GET / StaticPagesController#root

API Endpoints

users
POST /api/users - sign up

session
POST /api/session - log in
DELETE /api/session - log out

stories
GET /api/stories - fetches stories (filtered by data/params)
GET /api/stories/:story_id - returns a specific story
POST /api/stories - creates a story
PATCH /api/stories/:story_id - edits the story
DELETE /api/stories/:story_id - deletes the story

Claps
POST /api/stories/:story_id/claps - claps for a story
DELETE /api/stories/:story_id/claps - un-claps for a story

MVP 
goal: finish user auth by the end of Wednesday/Thursday 
	Users: can log in and out 

# eSports Manager 0.1.0-alpha

## About this release

This is the first release of eSports Manager, tagged as an _alpha_ version. This means that the game is not fully-featured, it is not battle tested, it **_will_** be full of bugs, and it does not represent the final product, it only serves the purpose of testing the ideas, see what works, what can be improved and **how** can we improve in these features.

Currently the game has a lot of features that have to be implemented, but just a few of them is enough to mark it as "playable". Going through the features and selecting the ones that are required for the game to work is really the key of making the first release.

## Background info

If I were to release the first version of the game only when it is feature-complete, it would probably come out as a buggy mess, and it would take me a lot of time to complete that. I plan on adding feature little by little, testing how they perform, fixing bugs, and then expanding them with other features. That is generally the best way to approach this.

With that said, if I want to release a full-featured manager game, we have to start small. I can't start by implementing every championship/league, trying to implement every attribute and implement the entire match live logic when I don't even know if the smallest components actually work. I have to guide myself through the releases, so I don't get lost in what I actually want to accomplish at each version. We have a lot on our plate, let's eat it one step at a time so we don't waste any food, alright?

That might frustrate some players that just want to play the finished product, but little by little, step by step, we are going to build a very good project out of these tiny progresses.

The list of features required for this game to be complete is enormous, and I have trouble trying to work things out because sometimes one depends on another feature being complete before we can actually implement others. For example: when I started working on the game I just wanted to get Match Live done as soon as possible. But how can I implement a Match Live feature without Match, Teams, Players and Champions? I implemented their classes, but now I had to assign these classes. I could do it manually, but I would only test a small number of cases, and I don't really like to **hard-code** these debugging cases. And after all, this game will also include an automatic database generation, so I did what I thought was best: implemented the generators, so I could generate teams, players and champions randomly, and I could test almost every case that I could think of. It is still not the best generation algorithm, there's a lot that we can improve on, but it is a start and it works pretty well for the purposes of this initial testing phase.

Now that this is done, what is keeping me from implementing the logic behind Match Live? We could say that is a little bit of indecisiveness and the over-thinking of how to implement this. A lot of ideas came to my mind, and I started writing some until I just scrapped them and started over, without really testing. I didn't really like how they were coming out, and they seemed over-complicated. I can't stop thinking how I'm probably making things harder for me, when they could actually be easier and less hard-coded.

I've been looking for inspiration in Bygfoot's code, which is the only project that actually accomplished what is being attempted here, but there's not a lot of info and documentation around how things work there, and just some comments here and there from the developers on what things actually do, which makes it a little bit harder to catch up with it. It still provided me with some valuable insights: the idea of tokens for events, the way that time in-game is implemented, and the live game commentary, all of these ideas are great, and I could try some of them here. But again, I have to build foundations before I can actually implement any of them.

I plan on making a lot of explanatory texts on the implementation of some features, and we could discuss different approaches, that would be a hella good documentation source for every developer, something that is lacking on Bygfoot, and it would also be a good exchange of knowledge between me and future contributors. But anyway, let's talk about the 0.1.0-alpha...

## Planned features

Getting back to the topic, I have been thinking a lot on what I would need to release a first version of the game, and it hurts me every time that I think I would release it without implementing awesome features such as leagues, championships, hiring players, talent discovery, news, etc. But I need the feeling of PROGRESS. If I keep delaying a release, it will just be postponed every time, and that makes me even sadder.

So, I have to cut down features for the first release. These are essential elements, they are completely necessary to get the feeling of the game. So here they are:
- [ ] Database Generation, which is composed by:
   - [ ] Player generation
   - [ ] Team generation
   - [ ] Champion generation
- [ ] Match Live logic implementation, including:
   - [ ] Event generation and handling
   - [ ] Match live loop
   - [ ] Probability calculations
- [ ] Manager creation
- [ ] Saving and Loading the game
- [ ] Automatic match assignment
- [ ] Simple GUI (currently provided by PySimpleGUI)

So in this first release you would be able to generate a database of players, teams and champions, choose the team you want to manage, and play against other teams that are assigned through an automatic assignment.

No database editor, no player progression, no hiring other players, no financial status, no finding new talents, no choosing leagues to play, no patch changing, nothing of the sort. Just plain and simple: pick up and play.

That is very stripped-down, I know, but this is what I have to focus on. If I wanted to include extra features into this initial release such as patch changing, or even firing players, that would add a lot of complexity, a lot of testing hours, debugging time, just to prevent that something does not break, and that adds a lot to development time. I have to know what works, and what can be improved! That's why this release has to be a very stripped down version of the game. It still provides a little gameplay experience to the final user, and I think that is important. Getting the feedback is what matters at this point.
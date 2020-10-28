# 10-4-2020

As I began to think of what to do with The Arena, I thought of what goal to pursue. Should I make it maze-like? What shape? Large? Small? There were a lot of questions to answer. In the end, I decided to make a map that speaks 'deathmatch' to me. An arena battle with a compact environment where combatants have to keep in motion or be struck down by their opponents, which I believe would work well with Quake's overall speed factor. Keeping Quake's tilesets and general atmospheric vibes in mind, I thought of using the aesthetic of a ruin or underground complex, such as a prison. Seeing how I wanted to keep the map compact, verticality would be crucial, or perhaps multiple floors. With this in mind, I set out to make a concept map.

# 10-5-2020

![Quake Map](https://user-images.githubusercontent.com/56273951/95032593-c96ee280-0680-11eb-8095-16813816a634.png)
Full-size image [here](https://user-images.githubusercontent.com/56273951/95032593-c96ee280-0680-11eb-8095-16813816a634.png)

I made a top-down 2D map of the first pass of The Arena. So far, my intention is for players to have to fight on two floors, with the center of the map being blocked off by a pillar on the first floor and the top of the pillar as a vantage point on the second floor. Various weapons sit at different cardinal directions with ammo, armor, and health pickups sitting at the rest, and the ever-popular rocket launcher in an exposed area in the center of the second floor that is accessed via ramps. Ramps in the inter-cardinal directions allow players to move between floors. The center area of the first floor contains more weapons, though it is partially exposed to the platform on the second floor. Overall, I believe this compact design will serve to keep players in a constant state of battle with the ability to take risks for an enhanced arsenal.

# 10-11-2020

I finished the greyboxing of The Arena. Trenchbroom wasn't as hard as I thought it'd be, though I did have some troubles at first with making octagonal shapes that remained as proportional as possible. The top-down 2D map was made with the help of some tools in Photoshop so I had to do some math and guesstimation for the same result in Trenchbroom. The map fits my vision in basic design, though I likely will increase the size and add some hallways after I get some feedback from playtesting.

# 10-13-2020

[Link to the video walkthrough of The Arena's greyboxing.](https://youtu.be/Nv5n2hJtAxE) There's some commentary over the video that gives my insight into the map's design.

# 10-18-2020

![Response 1](https://user-images.githubusercontent.com/56273951/96790278-232f1680-13bc-11eb-9797-67e6ba19e370.png)
![Response 2](https://user-images.githubusercontent.com/56273951/96790279-23c7ad00-13bc-11eb-8774-d4f2dfcadcd4.png)
![Response 3](https://user-images.githubusercontent.com/56273951/96790277-232f1680-13bc-11eb-9d7c-0fccea8ddd9e.png)

[Link to the full playtesting response form's results](https://forms.office.com/Pages/AnalysisPage.aspx?id=iPI-JJl3_E6v9f3k4_HJjcOYw_v4aeVNsJD6k6omhy9UM0tMQzI2OTk3VVY4RzlJTEQzSDYzM0hONC4u&AnalyzerToken=yNiKOS2903GDJ2QL6ouzAyTN6ltghU3m)

After playtesting, I found a few observations that needed some fine tuning and tweaking. I noticed that the match was a little _too_ hectic at times, with players respawning right in front of other players frequently (this was mentioned to me during the playtesting). My previous inclination that the map may be a little too small wasn't unfounded, as the players stated that, while the map was fun and had a good flow, the gameplay was a bit too quick for comfort. The middle room was avoided outside of the rocket launcher, which showed to me that the hallways were of a greater tactical power than the center, which is likely due to the rocket launcher's area damage being nearly unavoidable in the tight corridors. The middle also felt too safe, as players could easily go in there and camp, which would keep them from dying. The ramps between the first and second floor were also a tad too thin, which led to players running into the ceiling more often than they should have.

Some of my received feedback was vocal during the testing match, though much of it was given in the feedback form that I provided to players after they played the match, which I have posted the link to and pictured above. In the form, the players were asked a few questions, which varied from what they thought of the map's size, what they thought a dominant strategy was, and if they felt like the map's spawns were fair. I will likely provide an addendum to some of the questions in the future, though only for clarification's sake, as two of the questions were asking for something that a simple 1-10 can't easily provide without direction.

With this feedback, I figured out what I had to do in my next iteration. First, I would need to add a little more to the map, as having just the circular area in the middle and the halls wouldn't be enough variety to keep players entertained. Second, now that I was able to experience how quickly item pickups respawn (which is unfortunately impossible in single player playtests), which allowed me to see that the positioning of some items didn't work out the way I intended, which would likely be fixed by an expansion of the map's size. Lastly, I would have to do as I thought to before — blow the map's size up enough that it'd be more comfortable but not so much that it loses its charm and chaotic energy. Multiplying the size by 2x seems like it'd be enough for the sake of making improvements.

# 10-20-2020

I completed some iterations on the map. I will put some before and after pictures below to demonstrate the major changes.

![before 1 small](https://user-images.githubusercontent.com/56273951/96791726-95a0f600-13be-11eb-8e6f-956ebdce5ead.png)
![after 1 small](https://user-images.githubusercontent.com/56273951/96792379-e2d19780-13bf-11eb-8c1d-84c725438008.png)

While difficult to spot from a glance, I doubled the size of the map. This expansion included all hallways, ramps, pillars, and rooms. Walls were extended but not made wider. I moved the spawn points around to attempt to mend the respawning issue that I ran into in playtesting. Two spawn points are now on opposite inter-cardinal sides of the top floor, two are on opposite sides of the bottom floor (not the same sides as their top floor counterparts), and two were placed in the addition you likely can notice from the images.

![before 2 small](https://user-images.githubusercontent.com/56273951/96791727-95a0f600-13be-11eb-9a2d-17866f170d42.png)
![after 2 small](https://user-images.githubusercontent.com/56273951/96791732-96398c80-13be-11eb-8903-7c8054147964.png)
![after 3 small](https://user-images.githubusercontent.com/56273951/96791734-96398c80-13be-11eb-8d5b-39088e7da491.png)

Where there was previously a blank wall, I have added a set of hallways, with one connecting the eastern side of the first floor to the south side of the second floor and the other connecting the western side of the first floor to the north side of the second floor. Respawn points were added to the middle points of these hallways, with health kits being moved to the ends of the halls to incentivize using them strategically. There is a slight incline to achieve a small amount of verticality in this hallway, though it was largely for the sake of making an effective ramp.

# 10-21-2020

![before 3 small](https://user-images.githubusercontent.com/56273951/96791729-96398c80-13be-11eb-9cf2-05debe2b020e.png)
![after 4 small](https://user-images.githubusercontent.com/56273951/96791724-95a0f600-13be-11eb-9238-cbcec1632a97.png)

While a small change, I did add a small structural detail to the walls of the center chamber that don't have doors — that detail being small windows. The windows provide a sense of direction to the player, as well as providing a means for players to peek into the central chamber and eliminate players who might be camping the doorways in order to farm kills. The upper floor's windows also provide a means for players to eliminate someone who may be abusing the central pillar's cover, as they are now exposed from all four cardinal directions. I felt as if the map felt too claustrophobic without having extra lines of sight and cover, which I hope to have mended with the addition of these extra spots of vision.

# 10-26-2020

I recently performed another playtest. The results can be found [here](https://forms.office.com/Pages/AnalysisPage.aspx?id=iPI-JJl3_E6v9f3k4_HJjcOYw_v4aeVNsJD6k6omhy9URUg4TExXSTExM0o2SE5NR0s1NUkxU1ZRUi4u&AnalyzerToken=yNiKOS2903GDJ2QL6ouzAyTN6ltghU3m).

From the feedback I received, I was glad to see that the areas marked as the 'most fun' differed from last week, this time focusing less on grabbing the rocket launcher and then camping the hallways (likely spawn of the hallways being too tight previously) and instead stating that the hallways were fun to use, the center room felt usable due to the windows and their cover, and that there was actual strategy at play this time around. Spawn points were stated to be safer and less frustrating this time around. The map's size and placement of pickups had much better feedback as well. Overall the map was better received than its first incarnation and the players seemed to have much more fun playing it.

Very little feedback that I received needed much attention outside of the rocket launcher being perhaps a little too oppressive. As such, I will think on reducing the spawn rate of rocket ammunition if possible. For the feedback pertaining to the map feeling visually difficult to read, I will hope that my texturing and lighting will be sufficient to fix the confusion.

# 10-27-2020

![Texture](https://user-images.githubusercontent.com/56273951/97493051-61838300-1932-11eb-8e64-fcc11b88af28.PNG)

In texturing and lighting my map I sought to convey the idea of the map being a subterranean gladiatorial arena that was dug out of the earth and reinforced with iron to prevent wear from a constant assault of bullets and explosives. The lighting was to be dim to show that it is not naturally lit, instead only having the lights of torches to guide the combatants around (and, of course, some extra lights for the sake of being good for actual gameplay). I wanted everything that wasn't naturally stone to be manufactured, hence the metal pillar in the center with metal bridges leading to it.

# 10-28-2020

[![Thumbnail](https://user-images.githubusercontent.com/56273951/97495588-cdb3b600-1935-11eb-88ad-22843ec8ac82.png)](https://youtu.be/eWHjNLHYrdI)

[Link to the final walkthrough of The Arena.](https://youtu.be/eWHjNLHYrdI) My commentary provides my insight into the map's final design.

As a whole, I quite enjoyed making this map and experimenting with new tools. While Quake isn't my area of expertise, I believe that I have created a map that's fun and engaging to play. Hopefully someone out there will try it and enjoy it.
## Background

I plan to create a virtual drum machine loosely based on [this](http://sampulator.com/) one. I may add some kind of visualization in as a bonus, but I anticipate that the recording and local saving will be time consuming. 

## MVP

Users will be able to

1. Play audio files by hitting specific keys
2. Record a 4 bar audio loop that will save in the current window. Key strokes should automatically snap to the nearest 32nd note. 
3. Play back said loop
4. Record other audio loops in the same window that will not overwrite prior loops
5. Mute, solo, and/or play loops simultaneously
6. Display loops as rectangles that can be rearranged by click and dragging
7. permit user to change tempo

This project will also include 
* An About modal with some pointers on how to use 
* A production README

## Technologies, Libraries, APIs
* Web audio API
* JQuery
* Some kind of bundler?
* Something to make midi notes draggable

## Implementation Timeline

**Day 1**
* Get basic drum kit functionality, i.e. the user hits a key and a specific sound plays
* Figure out how to record, save, and loop user-created audio in the window

**Day 2**
* Allow user to play and pause their recorded loop
* Allow user to record loop on top of recorded loop
* Allow user to mute or solo any created loops

**Day 3**
* Make discrete MIDI notes draggable and snap to 32nd notes
* 

**Day 4**
* Styling
* 

## Challenges
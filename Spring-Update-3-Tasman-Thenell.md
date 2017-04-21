**P**rogress: Tristan and Scott have finally gotten back our test clock faces. A picture of the results with acrylic is included below but given our lack of experience with the process, things turned out very well. There was also a test cut done with wood which didn't turn out quite as well. 
![Clock Face Test Cut](http://i.imgur.com/LkmzNfb.jpg)
On the software side, I've written a simplified nixieClock set of the code as this was one of the original features our client requested. In addition, I wrote the original implementation of all the alarm code using vectors and C++11 features and getting real C++11 compliant vectors in Arduino code is a bit messy. As such, I wrote a stripped down vector/array implementation just for storing and sorting our saved alarms. 

**P**roblems: Code that isn't available or readily available in Arduino IDE. There are implementations of the vector object for Arduino but getting them involves including some massive libraries in the project. We decided against lumping in a reimplemtation of a bunch of STD library code in our project when we only wanted the basic functionality of one component.

The clock face is also coming along well but wood has been difficult to work with. Maybe it was just the cheap quality of the wood but we had terrible problems with splintering. To emulate some of the high quality DIY word clocks we've seen, we need to figure out how to get a nice look with wood.  

**P**lans: Play with more materials for the clock face, both for the material of the face itself and for the filler to put in the letters. They look alright without anything filling in but the letters aren't readable from very far away. 

As for code, I need to start writing up the final set of states for the version of the software we would like to show off at expo. For the past couple months I've been writing almost exclusively hardware abstraction libraries and now its time to switch gears. 
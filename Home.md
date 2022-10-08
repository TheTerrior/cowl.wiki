## Welcome

This project was created as a proof-of-concept for myself and as a learning experience. Creating my own language has helped me understand just how much work goes into designing new languages, and how complex existing languages are under the hood. Most of the functionality is somewhat abstracted from the user, because everything just works the way you'd expect it to and therefore you don't have to think about how it's implemented.

I coded the interpreter in Rust because I feel that it's an up and coming language that will make waves in the future. I will be coding the compiler in Go because it's already used by many people, both in industry but especially for personal projects, and I feel that gaining more experience in languages such as this one will help me in the long run.

Cowl is designed to be as natural as possible, which means easy for beginners to pick up and to understand core programming concepts like types, while also having all the functionality an advanced user would need. Concepts like higher-order and first-class functions felt very natural to me, and therefore I decided not to restrict the programmer much in this dimension. While I feel as though static typing results in better programming practices than what a language like Python would allow, I felt like for advanced users dynamic typing can be taken advantage of in creative ways, and therefore allowed their use while giving a small warning to discourage its use.

In general, Cowl is designed to have as few barriers to entry, and should step aside and blur into the background to allow you to make whatever you desire. It should allow you to optimize to your heart's content while giving you all the functionality you expect, without having to stress about following all the compiler's restrictions. This does mean that runtime errors exist, and that memory safety won't be guaranteed, but in all fairness most programming languages today are like this.

I hope you find as much enjoyment experimenting with this language as I did creating it.

Trivia: The name Cowl comes from "cowl neck" which is a scarf-looking piece on some sweaters and other such articles of clothing.
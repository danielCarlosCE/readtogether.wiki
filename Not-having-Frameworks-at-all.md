I came across [this](http://blog.wilshipley.com/2005/11/frameworks-are-teh-suck-err.html) interesting post, mentioned by the Big Nerd Ranch blog. So I decided to first try to layout my architecture without using frameworks and see how it goes.

***

We don't have libraries, so we organize our code by using **Folders**. That makes the configuration straightforward. But, visualizing this separation is hard. One of the benefits of using Libraries is that you can identify different "packages" in your application. 

![](https://github.com/danielCarlosCE/readtogether/blob/master/support-files/no-frameworks/folders.png)

***

We can have **separate test targets** for each Folder. While working in a specific Folder developers can create a temporary scheme with a specific test target so they can run tests by typing `Cmd + U`. 

![](https://github.com/danielCarlosCE/readtogether/blob/master/support-files/no-frameworks/schemes.png)

***

**Code Coverage** seems to be a challenge here. Xcode doesn't provide a way to see coverage for a specific Folder. We can try to use tools like Slather to solve this issue. For example, here's the comparison between Xcode total coverage and slather coverage for Persistence Folder

![](https://github.com/danielCarlosCE/readtogether/blob/master/support-files/no-frameworks/coverage.png)
![](https://github.com/danielCarlosCE/readtogether/blob/master/support-files/no-frameworks/slather.png)

***

With this approach, we can't use **Access Control** on its full. `public` or `open` won't matter much for us. For most cases that can be enough, but it's something to keep in mind. 

***

Opened Questions:

- What if we want to **share** a "Folder" with the community? Would that be possible without turning it into a Library?
- It doesn't seem we can use **versioning** for this? Is that a big drowback? 


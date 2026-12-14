Title: I'm a builder now
Date: 2026-12-08 08:00
Author: timothycrosley
Category: Personal
Tags: Personal, Career, AI, Building, Python
slug: im-a-builder-now
Description: After burnout, 8 months away from a keyboard, and watching AI reshape software engineering, I realized my identity was never "Python developer" — it was always building.
Image: https://timothycrosley.com/images/builder_now.jpeg

[![Hand-drawn graph of Things I'm Building over Time](images/builder_now.jpeg)](images/builder_now.jpeg)

It's been a while since I wrote here. Years. For a full 8 months of that, I couldn't bring myself to use a computer for almost anything. Certainly not programming.

Burnout? Certainly. But I've been programming since I was a kid, and I'm 37 now. I've had plenty of burnout, and through all of it programming was still my identity. This was something a little more involved.

## The end of 2019

This story starts at the end of 2019. I had just made this blog and many open source projects, and I was arguably at the top of my game. I was building tools for Python developers and being recognized at conferences. I felt like I fully knew who I was. I was a Python developer. Not the best, but a really good one, with a knack for taking complex things and making them simpler. By doing that, I could bring more people into the Python ecosystem I loved so much (and still do!).

The company I worked for at the time started migrating some core systems I loved tinkering with from Python to Go, with plans to migrate much more. I had also just reached 5 years there, which is exactly when I start to get a little bored and wonder what else is out there. Around the same time, I learned about serious misconduct at the company, and I didn't agree with how leadership handled it. I was one of a number of people who left over it.

I assumed my reputation in the Python community, my work ethic, my 10+ years of Python experience, and my enthusiasm would make it easy to find another Python job.

Indeed, at every Python shop I interviewed with, someone brought up isort. None of that resulted in a single Python job offer. Instead I got offers from shops that primarily used Ruby on Rails, Java, or Go. Eventually I got an offer from Stripe. It promised almost double what I had made before in cash compensation, with stock on top. But Stripe was a Ruby shop.

I hadn't expected the offer. Once the pure shock at the numbers wore off, I felt conflicted like never before. Weeks before I was set to join Stripe and say goodbye to Python, presumably for years, I was leading sprints at PyCascades. I spent a lot of that time matchmaking newer developers with projects, hoping for a symbiotic relationship: the project trains the developer and gives them portfolio fuel, and the developer stays long enough to meaningfully move the project forward. And inevitably I would be asked: How do I get a job working with Python? How did you?

All I could think was: I couldn't. I'm a sell out. A fraud. I'm not sure who I am.

## Stripe

So I made an informal trade in my mind, one that maybe does sum up to being a sell out, just a very frugal one. Stripe was paying me enough that I could stomach working with technologies I didn't want to, because I could save that money and later use it to work on what I wanted. I started learning Ruby. I read 3 books on it before I started and made a few small projects. I had it.

OK, I didn't have it. It's no secret that Stripe Ruby isn't vanilla Ruby. It would be really hard to run a financial company at Stripe's scale on vanilla Ruby. So once I got there, I had to learn it again. Still, I did okay. I just felt very uncomfortable. I went from being the one who really knew what he was doing, an expert, to being a member of a team, pulling tickets and making steady progress. It felt even worse because I was being paid so much more to be, in my mind, mediocre.

I had bad imposter syndrome almost constantly, from the beginning to the very end. I worked well into the night so I could feel like I had caught up and earned my salary at least a little. That of course meant no time for open source or side projects. The little extra time I had went to my family.

Then an email landed in every Stripe developer's inbox. Stripe was starting a Python team and needed one more developer to help found it: 2 engineers working together on Stripe's biggest Python problems. The other engineer had lots of experience with developer productivity at Stripe but only modest experience with Python in particular. Technically it was too early for me to switch teams, but I reached out to everyone I could to make it happen. I was willing to lose the job to get what I believed would be my actual dream job. And it worked.

### Python Infra

I said Stripe was a Ruby shop, and it is. But almost any company with Stripe's scale and ambition ends up using many languages. Python was used extensively at Stripe for machine learning and data science. And while Ruby had a large team of engineers supporting it, no one was supporting Python.

That meant limitless areas to improve. Everything the two of us touched quickly got much better, and it felt great. My salary finally made sense to me. I could be proud of being paid well instead of feeling like an imposter. This lasted a good year and a half, and it was some of the most thrilling and happy time of my career. I even used the thrill of a Python team to recruit Anthony Sottile to supercharge our path to Python support within Stripe. I learned so much from him (though I then felt humbled again, and unsure I was worth my salary).

## Java, then CI

The story I expected was that Python Infra kept growing, that I recruited more rock stars like Anthony, and that Python usage exploded as it became easier to use. That was naive. Instead a huge push came to start moving things to Java. Hiring was difficult at the time, so the Python team, along with many other teams, was rerouted to improving the experience of writing Java.

Anthony quickly moved on to greener pastures. I don't blame him. I still felt completely unable to get Python work outside of Stripe, and I had a young child at home, so I decided to stick it out no matter what. And save, save, save.

I put on a smile and did the tasks, and I felt completely incompetent. Why was Stripe paying me so much to do something I was so poor at? I didn't keep this to myself. I brought it up with management, skip levels included. They reassured me I was great. Maybe I was, but not at what they wanted me to do. After about 6 months I was middle of the pack at the Java work, and none of it brought me any joy.

When the march toward Java ended, I hoped to go back to improving Python at Stripe. Instead Stripe started a brand new Python team abroad, and my team was refocused on CI performance.

At first I was phenomenal at it, because there was a lot of low-hanging fruit. That early success led to me becoming the tech lead, a role that really stretched me. I didn't feel I had the expertise to lead a team in this area. But no one on the team came at it from experience, just curiosity and a willingness to learn, and it worked out well.

It followed the reverse of my usual curve, though, where I enter as a beginner and get better. As the obvious fixes ran out, impact got harder to come by. My eyes glazed over looking at the same build graphs, trying to tease a few more minutes off a P50.

Years passed, with me saving as much as I could, and that original compromise weighed on me more and more. Once I had saved enough to not need to work for several years, and knowing that what I really wanted was to work on Python, it got harder and harder to give the work my all.

Eventually, I quit.

## Ohio

I love the PNW. I love Seattle. Both are very expensive. A large part of my family is in Ohio and the rest are pretty close by. I hoped that in Ohio, the money I had saved at Stripe (and over the rest of my career) would mean I never had to work again. But programming had been my identity since I was a young kid, so I still wanted to do it. We settled on Columbus, Clintonville specifically, as the place most likely to give us enough PNW feel in the Midwest to be at home long term, with a decent and stable job market.

We loved Clintonville. But I found it very hard to find jobs at Python shops in Ohio, harder than Seattle in many ways. So I decided to look for any programming job. A month later I had 2 offers. One was from a healthcare startup that used Flutter and Dart and had already fully embraced AI coding. The other was from an exciting and promising robotics startup that was building its own AI, with Python as its primary language. It was the only Python job I was able to get an interview with and it had given me a job offer.

Everyone I talked to at the healthcare startup seemed happy and excited. They enjoyed their days and could feel the impact they were making. Everyone at the robotics company looked tired and as if they had been working long hours for weeks or months.

One of them used Python, though.

I took the robotics job.

## Technology choices matter less than I thought

I lasted a month. I thought I would come in and fix large swaths of the codebase: format everything nicely, add type checking, the things I had done on the Python team at Stripe. I quickly learned the culture didn't allow that. Every change needed sign-off from 3 people out of a list of only 5, and I wasn't sure all 5 were ever in the building at the same time. Initiative, improving things beyond your assigned task, wasn't something the company had set itself up to allow, let alone encourage. It turned out that physical projects like robotics have a much larger cost to failed experiments and so their engineering structure often ends up reflecting that.

I had a very empathetic and kind manager who tried to help me find ways to make an impact. But I was already burnt out from Stripe and I wasn't looking for a fight. I was looking to make an impact quickly and feel good about my contributions.

I called the healthcare startup and begged for the job I had originally rejected. They let me have it.

I didn't know Flutter or Dart, or how to make iPhone apps. You know, basically the job description of the job I had just taken. But I could learn, and I could certainly ask AI. I had already been coding with AI plenty on my own, so I was prepared. I was productive and making an impact immediately, without ever touching the technology I thought was so important to my happiness.

I had finally gotten the Python job, and it made me miserable within a month. The job with none of my technologies was the one I actually loved.

Still, I was very burnt out. And I missed Seattle. I also had enough money by then that forcing myself to work nonstop, even at a job I liked, felt wrong somehow. I kept having this thought: if I die tomorrow, having never spent any of this money I saved to buy time for my own projects, what will it all have been worth?

## Back in Seattle

So right at the end of 2025 I quit the job I actually loved and moved the whole family back to Seattle. As someone who always wanted to build stability for my family, I felt immense guilt, but also relief as we found our way back home.

I had always imagined that once I had time off, once I no longer had to do things for a boss, I would make so many cool Python projects I'd be unstoppable. Projects like hug, which I had lost time for, I could make 100x better without the demands of a job.

To my surprise, I felt no desire to do that. Worse, when I sat down at the computer to work on something in Python, or any programming at all, instead of the excitement I had always felt, I just felt sick, bored, and broken. I quickly stopped trying and decided to fully step away.

I spent about 8 months not coding and not building things, just focusing on my health, reducing costs (no income coming in!), and relaxing.

Something else happened during that time off: I was diagnosed with ASD. Programming, it turned out, was my special interest. That explained a lot. It explained why being a Python developer never felt like just a job to me, and why taking a Ruby job felt like betraying who I was. And it explained why sitting down at a computer and feeling nothing scared me so much more than ordinary burnout ever had.

Meanwhile, I kept seeing the things you could do with AI get more and more impressive. At first this filled me with unease. Everything I had worked so hard to become good at didn't even matter any more. How would I ever get a job again?

I had spent years of my life on turning ideas into code quickly, making code easier for programmers to maintain, and reducing the complexity of getting started. A lot of that felt silly now that AI could turn most of that complexity into plain English. The identity I thought I wanted, Python developer, expert, no longer seemed to exist in the same way, or to be worth aiming for. I seriously thought about studying to become an electrician.

## The praying mantis

A video that made the rounds recently captures the debate I was having with myself:

<https://www.youtube.com/shorts/yKlFRiydKFI>

In it, a programmer is bitter about newcomers and the loss of his craft, and a sage praying mantis shows him the error of his ways. It's very artistic and the creator clearly has talent. But the mantis comes across to me as superior, and the programmer only gets weak rebuttals, though I'm sure that's not what was intended.

The mantis talks about AI as if it were like any other change programmers or society have gone through. As if what's happening now is akin to someone being mad that the printing press made their careful handwriting useless. Sure, some of that is going on. But that's not the other side of this debate.

The other side is: this is different, because it isn't coming for how I build things, it's coming for the entire concept of building something. It's coming for creativity and intelligence, everything that until now we felt made humanity humanity.

There's a real feeling that AI is leaving nowhere to run. Yesterday you could be safe by being the first to use AI to accelerate normal coding. What feels like a day later (though really it was years), you need to manage many AI agents to keep up. And it took almost no time for the major AI labs to make spinning up agents all but automatic, no particular skill required.

I think people on both sides of the debate liked and shared this video because it offers something everyone wants right now: the illusion of certainty, normalcy, and control, in a situation that provides none of that.

We don't know if there will be clear places where human intellect is still useful in 10 years. We don't know if riding the AI wave will help you, or if some crazy event will stop all AI development and make the person who kept learning fundamentals the most in-demand person around. That uncertainty in the value of your skills has always been true to some extent, which is what the video alludes to. The difference is that the timeline is compressing, and compressing at an accelerating rate. Big changes to how you work used to happen over centuries, then decades, and now years. I wouldn't be surprised if it's soon months.

So the other side to the praying mantis isn't "I want to keep handwriting." It's that the past few years feel like as much change as the last 100, and each time I think I've found a safe place to put my humanity, AI does it better.

So where exactly am I supposed to go?

## Builder

Over time I started to use AI myself. And the spark of joy came back, the same one I felt programming in QBasic as a kid, then C++, then Python for the bulk of my career. This was fun. I could quickly make meaningful things that solved real problems.

Then, of course, the fear. If I can, anyone can. So little instruction, leading to so much output. Anyone can code now. Nothing I do is important.

It was that way for a while. Then I had a realization. My joy shouldn't come from how difficult something is. And just because something gets easier doesn't mean people will do it. Python was, in my mind, very easy, yet most people never write it. Making a YouTube video is easy, yet most people only ever watch them.

That's when it hit me. My identity wasn't that of a person who codes. It certainly wasn't that of a Python developer. My own career had been telling me so for years. I was happy on Python Infra because everything we touched got better. I was miserable in a Python job where I couldn't improve anything. And I was happy again in a language I had never used.

I'm a builder.

I had mistaken the tool for the interest. My special interest was never really programming. It was building, and for 25 years code was the only way I knew how to do it, so the two looked identical. It took AI pulling them apart for me to see which one I cared about.

That doesn't answer the mantis question. Builder isn't a safe place either. AI may well get better at building than I am, and I don't think anyone can base their meaning on one specialized skill any more. Keep growing your skills, sure. Don't let AI stop you. Heck, use AI to accelerate your learning. But put your meaning in something broader and more directional: creativity, creating belonging, building things.

I've stopped looking for a safe place. Being a builder was never about being one of the few who can. It's about wanting to. If AI gets better, I can build faster. If building gets easier, well, many people just have no desire to build. I do. I will always make things, and always try to push the envelope.

I started this blog around the time my daughter was born. My son was just born, and here I am, starting it again.

So I've started to build things in earnest again, now with far more time. I expect to finish [my 52 projects](https://timothycrosley.com/whoami), and I'm sorry for the delay. Talk to you soon.

~Timothy

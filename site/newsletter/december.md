---
layout: default
title: December Newsletter | Project Gutenberg
permalink: /newsletter/december.html
---

# – Project Gutenberg News – December 2026 –

—*Enjoy these eBooks. Share them. Celebrate them*.—

Contents

* We’re UP\!  
  * What Happened  
  * Free eBooks and Money  
  * Help Project Gutenberg Survive\!  
  * Status  
* Project Gutenberg’s book number \#80,000
* New Releases at Gutenberg.org \- November 2026 
* A selection of last month’s notable and interesting titles:  
* Links  
* Social Media  
* Newsletter Subscription

_Note: The website was down for 19 days. To celebrate being back up (and other holidays) we'll have a bonus edition later this month._

## We’re UP\!

Report from Eric Hellman, Executive Director

### What Happened

Over 15 years ago, a Project Gutenberg developer wrote a PHP web service to allow submitters of ebooks to upload HTML files and have a Python program called Epubmaker convert them to EPUBs. We can’t know if it did this in the context of a correctly configured webserver. At some point it became “Online Ebookmaker”, moved to newer servers, and was sporadically improved. The bottom line is that for many years this program has had a bonehead weakness: it allowed untrusted users to upload content into an unsecured area of the web server that we run ourselves.

Long story short, the weakness was discovered by a malicious entity, and a PHP file search program was uploaded to the server on November 14th. Soon, the attacker had found unsecured credentials belonging to our late CEO. At this point it should be mentioned that our main [gutenberg.org](http://www.gutenberg.org) site is hosted by iBiblio, a wonderful service that’s part of the University of North Carolina, while the hacked server was one we run ourselves in San Diego. 

Starting at 6AM ET on Sunday, November 15, the hacker used the stolen credentials to log into our catalog editing tool and add links to a porn site to the landing pages of 590 of our most popular books. These were noticed and reported by a volunteer staffer a little after 9AM ET November 15\. The PG technical staff was on the case, and by noon we had turned the site off. But because we don’t have “root” access to the iBiblio servers, we were unable to  invalidate our late CEO’s credentials there until one of our iBiblio partners did a Sunday evening check in.

When an intruder has access to a machine, you can’t just clean up the mess, you have to start from a known state. All our production tools on the server in San Diego that was hacked will need to be rebuilt; this will take some time. The source files for our books in North Carolina were untouched and multiply backed up. The HTML files that make up the website that you see at [gutenberg.org](http://www.gutenberg.org) were regenerated from our repositories. We were ready to restart the server with a backup of our database two weeks ago. So why did it take so long?

### Free eBooks and Money

Among its longtime peers – Internet Archive, Wikipedia, ArXiv – Project Gutenberg is a relative pauper. There’s not a lot of money in Free eBooks. We depend heavily on support from our readers. Our *total* expense budget for the 2026-2027 fiscal year is \$209,000. Archive of Our Own (AO3), which is similar to Project Gutenberg in many ways, spends almost 5 times that in a year\!

Project Gutenberg could not function without its volunteers and the crucial hosting support from iBiblio, a wonderful service whose home is the University of North Carolina. PG’s fiscal efficiency has been a great strength and a source of its longevity. But its collection and popularity have outgrown the capacity of an all-volunteer staff. We currently deliver an average of 4 million eBook files *every day*, about ten times the volume just 2 years ago\!

Compare this to the commercial eBook world. WordsRated, a publishing industry analyst, has estimated that in 2021, 191 million eBooks were sold. Project Gutenberg’s current download rate is about 1.5 billion per year. This doesn’t count books that are delivered by our mirrors, or by the countless number of sites that redistribute our books. It *does* count the books that get scraped by AI bots.

AI has been a major source of stress for us. We estimate that 90% of our traffic is from stupid AI scraping bots. (They would not be a problem if they used our one-click tarball of our entire text collection\!) Dealing with the flood of traffic has consumed much of our development bandwidth and distracted us from the job of securing our very obscure backend services. You’re probably aware of how AI’s are discovering vulnerabilities in widely used tools, but they’ve also made it easy for unskilled hackers to find easy but obscure targets for their felonies – that’s what led to our November shutdown.

To put the site and its supporting services back in action has been a full-time effort for our team. Leading the effort is Casey Peel, who, as a 20-year volunteer, upgraded much of the code and infrastructure at Distributed Proofreaders, the organization that produces more than half of our new books. Earlier this year he decided to quit his day job to do consulting, and we were fortunate to be his first consulting client. Robert Tonsing, a long-time key volunteer, stepped up to work part-time as part of the development team. Zach Rosario, who joined us as an intern after graduation, has stayed as a full-time employee to help with the rebuild. 

This effort was not something we budgeted for. In November we spent \$23,000, mostly to pay this team. Compare that to our budget of \$17,000/month or our donation income of \$12,400 in November (40% more than 2025\!). Our fiscal year cash deficit for the five months ended Nov 10 was about $32,000. December and January are typically our biggest donation months, and we hope that will again be so. Luckily we have some reserves, thanks to a bequest we received in January.

Words Rated: [wordsrated.com/ebooks-sales-statistics/](https://wordsrated.com/ebooks-sales-statistics/)

Legacy Donations: [gutenberg.org/legacy.html](https://www.gutenberg.org/donate/legacy.html)

### Help Project Gutenberg Survive\!

If you’ve read this far, you’re probably already a donor or thinking about becoming one. But there’s something more you can do. Help us thank the people we depend on.

I promised above to tell you why the outage lasted 19 days. I mentioned that we depend crucially on the support of iBiblio, and the team there understands deeply how important Project Gutenberg is. iBiblio, in turn depends on IT staff at UNC, including the UNC Information Security Office (ISO) team. It took much longer than we expected for that team to review our cleanup and security plan. Guess what? We are currently living through a “vuln-pocalype” resulting in various ways from advances in AI. You’ve probably heard about Air Traffic Control shutdowns. European freezers getting hacked. Even banks and spy agencies getting hacked. You may even have heard of AO3 suffering a lengthy outage. Sites all over the world are dealing with intrusions of all types. Apparently this was the case at UNC, leading to the backlog at UNC and our delay in getting approved to turn back on. We will certainly need their help in the future. Have you heard of post-quantum encryption?

You can help us express our appreciation for the work that UNC ISO does. Send them a “Thank You” with a nice holiday card. The old-fashioned way, with a postage stamp\! The address is: 

    ITS Information Security Office, UNC-Chapel Hill  
    440 West Franklin Street, CB 1150  
    Chapel Hill, NC 27599-3420

Our social media and helpdesk teams are also deserving of thanks - they did their best to keep you informed and aware of alternatives during the shutdown. 

To all the volunteers, readers and users who expressed their thanks and anxieties during the shutdown, your words and patience are so appreciated!

* Support Project Gutenberg: [https\://www.gutenberg.org/donate/](https://www.gutenberg.org/donate/)

### Status

* The main website came back up on December 4\.  
* It will probably be 2-3 weeks before our production toolchain will be fully operational, we hope to start emptying the backlog by the end of this week.  
* Yes, we’re using AI tools to secure our rebuilt tools against AI  
* The bots came back and started overwhelming the site on December 6, resulting in 504 errors for many users.  
* Before the shutdown, we were in final testing of Fastly, a content delivery network that will greatly speed up our website. We turned it on, December 7, no more 504s, for now\! Thank you Fastly\!

Fastly: [https://www.fastly.com/](https://www.fastly.com/)

## Project Gutenberg’s book number \#80,000

Just before the shutdown, we reached a milestone: eBook \#80000: John J. Audubon's “The Birds of America”, volume 1\.

After publishing the famous “double-elephant” folio, and the “Ornithological Biography” (also at PG) containing the descriptions, Audubon combined them into a more publicly accessible “royal octavo” edition. Even that cost subscribers \$100 in 1840\.  In today’s purchasing power that would be \$25,000 to \$50,000. It also included 65 new images.

Thanks to the Smithsonian for providing the images to the Internet Archive. Since all the original images were hand colored there is substantial color variation; this copy is exceptional, even compared to a 2016 reprint. It required unusually little touch up, except for some edge discoloration.


## New Releases at Gutenberg.org \- November 2026 

In the last month PGLAF added another 107 new public domain eBooks to the PG catalog. Another 15 were added, but were re-posted in December due to our down-time. Of these 55  were produced by PGDP.  Thank you to all the volunteers who have helped to make these new titles freely available to the world.  

The month’s eBooks are listed here (the list was getting too long for the newsletter\!):

[https\://www.gutenberg.org/newsletter/202611.html](https://www.gutenberg.org/newsletter/202611.html)

### A selection of this month’s notable and interesting titles:

* [Il Pentamerone; ossia, La fiaba delle fiabe, vol. 1/2](https://www.gutenberg.org/ebooks/79919/) - Giambattista Basile
* [Narratives of the rites and laws of the Yncas](https://www.gutenberg.org/ebooks/79927/) - Francisco de Avila et al.
* [A history of Japanese colour-prints](https://www.gutenberg.org/ebooks/79936/) - Woldemar von Seidlitz
* [The complete poetical works of Geoffrey Chaucer, now first put into modern English](https://www.gutenberg.org/ebooks/79952/) - Geoffrey Chaucer
* [First lessons in Geometry](https://www.gutenberg.org/ebooks/79951/) - Thomas Hill
* [The poems of Ossian](https://www.gutenberg.org/ebooks/79976/) - James Macpherson et al.

(this list omits books posted in November, but which have been re-posted in December due to our down-time.)

## Links

* Support Project Gutenberg: [https\://www.gutenberg.org/donate/](https://www.gutenberg.org/donate/)  
* Distributed Proofreaders: [https\://www.pgdp.net](https://www.pgdp.net)  
* Registered, operational mirrors: [https\://www.gutenberg.org/MIRRORS.ALL](https://www.gutenberg.org/MIRRORS.ALL)

## Social Media

* Facebook: [https\://facebook.com/project.gutenberg](https://facebook.com/project.gutenberg)    
* New eBooks: [https\://facebook.com/gutenberg.new](https://facebook.com/gutenberg.new)

* Mastodon: [https\://mastodon.social/@gutenberg\_org](https://mastodon.social/@gutenberg_org)    
* New eBooks: [https\://mastodon.social/@gutenberg\_new](https://mastodon.social/@gutenberg_new)

* Bluesky: [https\://bsky.app/profile/www.gutenberg.org](https://bsky.app/profile/www.gutenberg.org)\>    
* New eBooks: [https\://bsky.app/profile/new.gutenberg.org](https://bsky.app/profile/new.gutenberg.org)  
    
* Reddit: [https\://reddit.com/r/projectgutenberg](https://reddit.com/r/projectgutenberg)  
* LinkedIn: [https\://www\.linkedin.com/company/60825610/](https://www.linkedin.com/company/60825610/admin/dashboard/) (new\!)


  
If you use social media you are invited to respond with upvotes, comments or questions. Your shares and reposts help spread awareness of Project Gutenberg’s library.

## Newsletter Subscription

Project Gutenberg’s monthly newsletter mailing list (subscribe or unsubscribe here):  [https\://lists.pglaf.org/mailman3/lists/gmonthly.lists.pglaf.org/](https://lists.pglaf.org/mailman3/lists/gmonthly.lists.pglaf.org/)


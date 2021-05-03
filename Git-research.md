Git version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. Many people versions control is copying a file in a new directory, which is very likely to forget, or to overwrite. With Git that problem is solved, and Github is basically just a social platform build around Git. 

## What is Git? And what about the history of Git?

With version control the changes to a file are recorded over time so you can recall any specific version later. For example: a webdesigner keeping every version of an image. With Git you can also see a previous state, compare two states and see who introduced an issue. Or for example when there has been changes you can see who did that.

Git got developed when Linux kernel and Bitkeeper broke down. The Linux team developed their own tool based on the lessons they had learned. The tool needed the following goals: 

1. Speed
2. Simple design
3. Strong support for non-lineair development
4. Fully distributed
5. Able to handle large projects 


**Local Version Control Systems**

With local version control you copy a file into another directory. (introduction). Which is very error prone: forgetting the directory or writing to the wrong file. Local version controls were developed for this issue, with just a simple small database to keep changes. But still... very error prone. 

**Centralized Version Control Systems**

These systems have a single server that contains all the versioned files and a number of clients that check out files from that central place. This is the standard and used for collaboration.

**Distributed Version Control Systems**

When the Centralised VCS goes down, clients are able to copy their repositories to the server to restore it. Clients fully mirror the repository, even including its full history. 


## How does Git work?

With Git , data is just like snapshots. Every time you commit a change Git takes a 'snapshot' of your change and saves that. Most operations in Git need only local files and resources to operate. The entire history is right there on your local disk. Git reads it directly from your local database instead of the history of the server. Offline also works in this case, you can upload it once you are online again with Git. 

Git stores everything in its database not by file name but by the hash value of its contents. So it is very difficult to loose something on Git or not to be able to find it back. 

Git has three main states that your files can reside in.

Modified: you have changed the file but have not committed into your database (yet)
Staged: you have marked a modified file in its current version to go into your next commit snapshot.
Committed: the data is safely stored in your local database. (done)


## Implement my Git strategies

Mijn Git strategie (gebaseerd op de theorie die ik nu doorgenomen heb, dus misschien wijzigt mijn strategie hierin nog). Wat belangrijk is, is het vaak maken van een backup. Verder is het belangrijk om een workflow te kiezen , je hebt distributed en branch workflows. Bij het maken van commit Messages is 50-75 karakters gemiddeld goed, om op de eerste regel een korte samenvatting van je wijzigingen te geven. Het is verder belangrijk om up to date te blijven, vaak commits te maken en hier Messages aan toe te voegen. Ik denk dat ik gebruik ga maken van issues in plaats van projecten, omdat in de theorie dit duidelijk behandeld wordt en dit bij blok tech op Github ook gebruikt wordt en goed werkt. Je kan hier gelijk bij en dit gelijk zien. 

(2e versie:)
Na het werken met Git ben ik tot de volgende conclusie gekomen: Ik heb Github Desktop geïnstalleerd, en dit samen gezet met terminal en VS code. Wanneer ik nu wijzigingen maak in VS Code kan ik deze zien, en pushen naar Github. Verder kan ik op Github Desktop dan weer zien welke wijzigingen er zijn geweest en deze online naar mijn repository pushen. Dit had ik eerst nog niet voor elkaar, ik had er wel onderzoek naar gedaan maar nu klopt alles daadwerkelijk en werkt het. Wel zo fijn. 


Geraadpleegde bronnen:
https://git-scm.com/book/en/v2
https://chris.beams.io/posts/git-commit/
https://sethrobertson.github.io/GitBestPractices/#workflow


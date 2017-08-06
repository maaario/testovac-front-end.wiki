## Why?
This frontend should eventually replace web pages of the following competitions and events:
- [Summer school KSP](https://testovac.ksp.sk/) (success)
- [IOI selection camp](http://people.ksp.sk/~testovac//welcome.php), CPSPC in Slovakia
- Offline programming competitions at [KSP camps](https://www.ksp.sk/akcie/sustredenia/) or any other events
- [Zenit](http://zenit.ksp.sk/)
and maybe could be used also for other pages:
- [Olympiad in Informatics submit/whole](http://oi.sk/oisubmit/)
- [ACM preparation](http://people.ksp.sk/~acm//problems.php)
- UK FMFI courses, such as [ADS](http://foja.dcs.fmph.uniba.sk/eval/), [Programming](http://prog.dcs.fmph.uniba.sk/), TEA, OS
since their web pages are old, difficult to maintain (PHP), undocumented and it is hard to run a new instance. 

The design should take into consideration all traits specific to each of aforementioned usages.

## Requirements
Easy to use 
- both to users (competitors) and administrators
- intuitive navigation

Easy to maintain a running instance (by competition organizers, teachers)
- most common changes can be done without admin interface
- simple admin interface 

Easy to run a new competition / instance
- to run a new competition it is only neede to create one (a few) object in database (there could be one server supporting multiple sites)
- to run a new sever instance everything can be configurable without a change in code - only be settings in local `.env` or `settings.py` file 

Modifiable to suit needs of every competition
- custom design
- custom results computation (a new python code will always have to be added for new results computations)
- custom set of text pages (e.g. for rules)

Supporting multiple laguages
- pages with text content
- system texts
- task statements

Documented
- system and user documentation

Tested

## How?

### Apps
Users
- django user: name, password, groups 
- views: register, login (change password?, forgot password?)

News

Wiki
- views: article, home article
- main articles included in menu

Submit 
- will be replaced by [https://github.com/trojsten/submit](https://github.com/trojsten/submit)

Competition
- views: competition selection, contest list, task list
- models: 
	- competition: name, public / private, user-groups, result types, archive settings
	- (contestgroup (e.g. year) - a collection of contests)
	- contest: name, number, comp., start, end, is-visible
	- task: name, number, contest, max-points, statement, (solution)

Results
- categories of competitors in results - competititors (group OI-A / OI-B competitors), random bystanders (not present / not qualified), admns
- result freezing
- views: results of whole competition (e.g. multiple rounds together), results of one contest, statistics (points per input set / how many people solved this task) 
- graph of competitors' scores development in time 

Archive of past years
		
### Access rights
Anyone: welcome, wiki articles, archive results, tasks if competition/contest is public

Signed in: 
	- private comepetition (e.g. FMFI course) - hidden content, until user is a part of group / option to contact organizer
	- public competition - tasks, results, news, submits, archive,

Admin, Superuser - can see everything if he is in the group of competition organizers

### Scopes
competition specific: news, wiki

contestgroup specific (if this group is selected, instances of following models are filterd): tasks, results, submits?

contest: results (result table for 1 contest)

### Customization
Accessible competitions can be viewed at the top panel and switched (such as at [https://www.ksp.sk/](https://www.ksp.sk/)).

Competition specific settings can be tied to _site_ model, thus competition could be defined (almost) only in database:
- rules: results generation
- statements backend: task statement rendering
- design
- SETTINGS

#### Other settings		
- archive includes old task statements (e.g. Zenit) or results only (e.g. selection camp)
- successful submits of other competitors can be browsed (e.g. ADS)
- results tables
- LIVE competition (for OI, selection camp) - access of the competitors is restricted to only this competition / contest

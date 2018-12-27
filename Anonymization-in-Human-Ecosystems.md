Human Ecosytems potentially allows you to collect large amounts of public data from millions of people.

This is not a good idea, usually. We've spoken about this multiple times, for example [HERE](https://medium.com/@xdxd_vs_xdxd/righe-su-un-database-9270c0498409), and in our research center's [GDPR Policy Page](https://www.he-r.it/gdpr-how-we-approach-it-here-at-her/).

So, in practically all scenarios in which you can use Human Ecoystems to do something, it is usually a great idea to anonymize things on your database. After all, you do want to research the ways in which social phenomena happen on social network, but you do not want to be the next Cambridge Analytica, do you? ;)

The way we chose to do this, is to genenerate some strong [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) the first time you use the Human Ecosystem platform in an environment, put it somewhere safe and out of reach by hackers, use it to encrypt all configurations and, then, to generate additional salt for each row in the database that might contain some personal data (basically the "content" and "subjects" tables on the DB), and use it to hash the required fields (names, nicknames, links to profile pages, etc).

In this way we are not even able to access the plain text version of these fields ourselves (much as it happens for users' passwords: even the service provider can't know them).

This is the first step into making HE a tool which is GDPR compliant out-of-the-box.

Right now it is not.

As you can see in our research center's [GDPR Policy Page](https://www.he-r.it/gdpr-how-we-approach-it-here-at-her/), we have a series of separate tools to address GDPR's administrative, customer relationships and legal requirements, according to which, for example, you, as a user of social networks, may ask us to tell you which data we have abut you, where it comes from, to correct it, delete it, and prevent from collecting ever again. These tools are not yet in this open source package, and they will be integrated across 2019.

The anonymization features which we introduced in this new release are a first step in this direction.

## Configure anonymization

To configure anonymization in youe HE instance, you simply have to go to the [ResearchElement.php](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/blob/master/src/Model/Entity/ResearchElement.php) in your "src/Model/Entity" folder and find, right after the class definition, this row:

`public $anonimize = true;`

If you set it to "true", anonymization will be turned on, if you set it to "false" it will be switched off.

## Anonymize researches you have already started

You might have started a series of researches using HE, and you might like to anonymize them.

We have provided a [CakePhp Shell Task](https://book.cakephp.org/2.0/en/console-and-shells.html) to do this.

If you use your command line to access your HE main folder (the one in which the "bin", "src" and "webroot" folders are) you can access a command that will anonymize all of your HE database.

It goes like this:

`bin/cake anonimize anonimize`

**WATCH OUT! This command WILL ALTER YOUR DATABASE.**

It will make all data from your researches anonymous: you will not be able to know who these people are, or what the link to their profile page is, or what their nikname is. Mentions in posts will be anonymized. And so on.

All the structure of the social interactions will be maintained.

All the hashtags and web links will be maintained.

But everything else will be transformed in a way that no data referrable to a single person will be maintained in the DB.

Please execute this command in a test, sandboxed installation of HE on your machine, to inspect if the command does what you expect, and only then apply it to a live, working machine with actual data on it.
Welcome to the pburkholder.github.io wiki!


Scratch pad for My DevOps journey


Raised Midwest, religious community, father was a theologian and peace activist
- learned about non-violent conflict resolution and a propensity to speak truth to power (not always to my benefit)

Physics major, HS teacher - Love the formal application of math and principles to real world problems, also to share in my enthusiam

Grad school in Geophysics. First introduction to Unix, sent off to Siberia with Sun Workstations. Learned how not to attach SCSI drives to a running Sun 4u system (spin up drive first, then attach). Kept things a float by learning to read MAN pages and reading Nemeth's guide to Unix System Administration (the red book)

My first job after Grad School was to join my future (and current) wife Shannen in Johannesburg, SA, where I had responsibility for running the field program for a joint US/SA seismology experiment across SA, Zim, Bots. I soon realized that the students we were bringing in were stuck w/o any proper data processing. Got a dozen Sun and IRIX systems from Anglo, Goldfield and DeBeers, cobbled together to get a lab of 8 working systems.

I first realized the principle of "Delight your Users" -- Computers are shit, people suffer using then, those of us with skills can make a difference in their lives.

I transitioned from Geophysicist to Research Lab support until a few years later I was on a development team at the Nat'l Center for Atmospheric Research running an online library. I was Ops specialist.  From a few years of attending and participating in Usenix LISA conferences I had learned:
- to automate systems and orchestration, with CfEngine and my own scripts with Make and M4 and env vars
- to write tests for my changes (write test, observe failing test, write configuration change, apply, retest)
- to work together with the developers, sitting in on the planning meeting and reviews, giving them tools to access logs and monitors, and to let them launch updates (but with me at their shoulder) and to enable daytime releases.

We moved to the DC area for my wife's job, and I was excited to land a position with NIH/NCBI - which supports genomic research and great public tools like PubMed. It was the first time I had the chance to work with HPC and a systems numbering in the 100s of nodes. 


Where this is heading:
- dev/ops separation didn't work / mistrust / mis-aligned incentives

Moved to Agile teams:
- still separation
- finally saw Allspaw/Hammond and caught the DevOps bug
- Adam Jacob woke me to the relative unimportance of uptime.

Small StartUp - AWS - fully automated
- still needed Ops to run deploys, midnight releases, HiPAA deemed incompatible with info sharing, but learned a lot of AWS, Puppet, Chef and orchestration

Chef

Here's the pattern:
- Trust
- 
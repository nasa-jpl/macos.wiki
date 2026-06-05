This is the email from Carl on 6/2/26:

Luis and I met today to get all of our major MACOS tasks written down and think though our current priorities.  I made an effort to organize our thoughts on the [MACOS confluence page](https://wiki.jpl.nasa.gov/x/y938Mw).  I will keep a different version on the other network with project specific priorities too.  I think Dave might not have access to the internal confluence page right now.  There is a fancy exported PDF attached.  Please let us know your thoughts when you have some time.  I don't expect that we will be able to have a meeting with all of us anytime soon.  If you can reply with your brief thoughts, maybe we can have a quick email chain conversation about the following 3 questions/first tasks:

    Agree on the proposed architecture for the public git repo https://github.com/nasa-jpl/macos/
        api
            GMI
            Mmacos
            pymacos
        build
        doc
        src
        test
        tools
            rx_converter
            rx_generator
            segmirmaker
            sensitivity_engine
        .gitignore
        CLAUDE.md
        CMakeLists.txt
        LICENSE.txt
        README.md
    Which MACOS API do we want to adopt for a generalized sensitivity engine?
        It sounds like Dave is well on the way using mmacos in [e5hex1](https://github.com/nasa-jpl/MACOS_resources/tree/opt-dev/mmacos/examples/sensitivities/e5hex1)
    We need to declare a documentation style/framework
        [Andrew G Kee](https://wiki.jpl.nasa.gov/display/~akee) What do you recommend?
        Maybe this can be done like the lentil documentation?
        If yes, help get Dave started with a blank slate from him to work on

Our proposed roles are:

    Carl and Mitch will establish priorities
    Luis and Dave will continue development
    Scott will manage the public macos release on github
    Andy will help us stick to SW development process and documentation (please!)

Our current priorities are:
Bolded tasks are top priorities.

    Updating public release (https://github.com/nasa-jpl/macos/)
        [Scott Basinger](https://wiki.jpl.nasa.gov/display/~sab) Purge branches, commit history, prepare for "going public"
        [Luis F Marchen](https://wiki.jpl.nasa.gov/display/~lmarchen) Incorporate standardized compilation (linux, windows with cmake and/or shell scripts)
        (All: [Scott Basinger](https://wiki.jpl.nasa.gov/display/~sab) [Luis F Marchen](https://wiki.jpl.nasa.gov/display/~lmarchen) [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) [Andrew G Kee](https://wiki.jpl.nasa.gov/display/~akee) [Mitchell Troy](https://wiki.jpl.nasa.gov/display/~mtroy) [Carl R Nissly](https://wiki.jpl.nasa.gov/display/~crnissly) ) Agree on MACOS Public git Architecture layout
        Reorganize and incorporate unified MACOS git repository (Architecture to the right that merges macos and macos_resources)
            Migrate API's from macos_resourses to macos
            Modify compilation accordingly
    macos src
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) Migrate from npsol to slsqp (open source optimizer)
    mmacos
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) General feature development
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) Sensitivity engine development, documentation, demonstration
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) Documentation
    General Documentation 
        [Andrew G Kee](https://wiki.jpl.nasa.gov/display/~akee) Help us establish a documentation framework to capture full public MACOS, installation, src, each api.
            Maybe this can be done like the lentil documentation?
            If yes, help get Dave started with a blank slate from him to work onLuis and I met today to get all of our major MACOS tasks written down and think though our current priorities.  I made an effort to organize our thoughts on the [MACOS confluence page](https://wiki.jpl.nasa.gov/x/y938Mw).  I will keep a different version on the other network with project specific priorities too.  I think Dave might not have access to the internal confluence page right now.  There is a fancy exported PDF attached.  Please let us know your thoughts when you have some time.  I don't expect that we will be able to have a meeting with all of us anytime soon.  If you can reply with your brief thoughts, maybe we can have a quick email chain conversation about the following 3 questions/first tasks:

    Agree on the proposed architecture for the public git repo https://github.com/nasa-jpl/macos/
        api
            GMI
            Mmacos
            pymacos
        build
        doc
        src
        test
        tools
            rx_converter
            rx_generator
            segmirmaker
            sensitivity_engine
        .gitignore
        CLAUDE.md
        CMakeLists.txt
        LICENSE.txt
        README.md
    Which MACOS API do we want to adopt for a generalized sensitivity engine?
        It sounds like Dave is well on the way using mmacos in [e5hex1](https://github.com/nasa-jpl/MACOS_resources/tree/opt-dev/mmacos/examples/sensitivities/e5hex1)
    We need to declare a documentation style/framework
        [Andrew G Kee](https://wiki.jpl.nasa.gov/display/~akee) What do you recommend?
        Maybe this can be done like the lentil documentation?
        If yes, help get Dave started with a blank slate from him to work on

Our proposed roles are:

    Carl and Mitch will establish priorities
    Luis and Dave will continue development
    Scott will manage the public macos release on github
    Andy will help us stick to SW development process and documentation (please!)

Our current priorities are:
Bolded tasks are top priorities.

    Updating public release (https://github.com/nasa-jpl/macos/)
        [Scott Basinger](https://wiki.jpl.nasa.gov/display/~sab) Purge branches, commit history, prepare for "going public"
        [Luis F Marchen](https://wiki.jpl.nasa.gov/display/~lmarchen) Incorporate standardized compilation (linux, windows with cmake and/or shell scripts)
        (All: [Scott Basinger](https://wiki.jpl.nasa.gov/display/~sab) [Luis F Marchen](https://wiki.jpl.nasa.gov/display/~lmarchen) [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) [Andrew G Kee](https://wiki.jpl.nasa.gov/display/~akee) [Mitchell Troy](https://wiki.jpl.nasa.gov/display/~mtroy) [Carl R Nissly](https://wiki.jpl.nasa.gov/display/~crnissly) ) Agree on MACOS Public git Architecture layout
        Reorganize and incorporate unified MACOS git repository (Architecture to the right that merges macos and macos_resources)
            Migrate API's from macos_resourses to macos
            Modify compilation accordingly
    macos src
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) Migrate from npsol to slsqp (open source optimizer)
    mmacos
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) General feature development
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) Sensitivity engine development, documentation, demonstration
        [David C Redding](https://wiki.jpl.nasa.gov/display/~dcr) Documentation
    General Documentation 
        [Andrew G Kee](https://wiki.jpl.nasa.gov/display/~akee) Help us establish a documentation framework to capture full public MACOS, installation, src, each api.
            Maybe this can be done like the lentil documentation?
            If yes, help get Dave started with a blank slate from him to work on
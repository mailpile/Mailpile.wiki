setup                                                       Enter setup flow
    load                                                        Load or reload the metadata index
    idlequit [<timeout>]                                        Shut down Mailpile if it has been idle for a while
    interact  
  q|quit     [restart]                                          Exit Mailpile, normal shutdown
    rescan   [full|vcards|vcards:<src>|sources|mailboxes|both|mailbox:<id>|<msgs>]
                                                                Add new messages to index
    wait      
    optimize [harder]                                           Optimize the keyword search index
    cron     [<job> <--trigger|--interval <n>|--postpone <hours>>]
                                                                Manually edit or display the background job schedule
    gpg      <GPG arguments ...>                                Interact with GPG directly
    health                                                      Check and report app health
    browse_o                                                    Launch browser and exit, if already running
    cat      </path/to/file> [>/path/to/output]                 Dump the contents of a file, decrypting if necessary
    cd       <.../new/path/...>                                 Change working directory
    cleanup                                                     Perform cleanup actions (runs before shutdown)
    login                                                       Authenticate a user (log in)
    logout   [<session ID>]                                     De-authenticate a user (log out)
    ls       [-a] [-d] [</path/*.foo> ...]                      Display working directory listing
    pidfile  </path/to/pidfile>                                 Write the PID to a file
    pipe     [e@mail.com|command|>filename] -- [<cmd> [args ... ]]
                                                                Pipe a command to a shell command, file or e-mail
    ps                                                          Display list of running threads, locks and outstanding events.
    www      [<host:port/path>]                                 Just run the web server
    backup   [download]                                         Generate an encrypted backup of Stuff
    motd     [--silent|--ifnew] [--[no]update|--check]          Download and/or display the Message Of The Day
    vcards   [--lines] [<terms>]                                Find vcards
    cached   [<cache-id>]                                       Fetch results from the command cache.
    output   [json|text|html|<template>.html|...]               Choose format for command results.
    eventlog [incomplete] [wait] [<count>] [<field>=<val> <f>!=<v> <f>=~<re> ...]
                                                                Display events from the event log
    gui      [<secret>] [main|watch] <port>                     Connect to a waiting gui-o-matic GUI
  u|undo     [<Event ID>]                                       Undo either the last action or one specified by Event ID

    append   <section.variable> <value>                         Add a new value to a list (or ordered dict) setting
    language                                                    List available languages
  S|set      [--force] <section.variable> <value>               Change a setting
  U|unset    <var>                                              Reset one or more settings to their defaults
  P|print    [-short|-secrets|-flat] <var>                      Print one or more settings
  A|add      [+<tag>] [--<option>] [account@email] <path/to/mailbox>
                                                               
  h|help     [<command-group>]                                  Print help on Mailpile or individual commands.
    plugins  [<plugins>]                                        List the currently available plugins.

  s|search   [@<start>] <terms>                                 Search your mail!
    unthread                                                    Remove a message from a thread.
  n|next                                                        Display next page of results
  p|previous                                                    Display previous page of results
  o|order    <how>                                              Sort by: date, from, subject, random or index
  v|view     [raw] <message>                                    View one or more messages
  e|extract  <msgs> <att> [><fn>]                               Extract attachment(s) to file(s)

    tag      [--conversations|--messages|--force] <[+|-]tags> <msgs>
                                                                Add or remove tags on a set of messages
    tags     [<wanted>|!<wanted>] [...]                         List tags
    filter   [new|read] [notag|maketag] [=<mid>] [<terms>] [+<tag>] [-<tag>] [<comment>]
                                                                Add auto-tag rule for current search or terms
    contacts [--lines] [<terms>]  
    profiles [--lines] [<terms>]                                Find profiles
    groups   [--lines] [<terms>]                                Find groups

  C|compose  [ephemeral]                                        Create a new blank e-mail for editing
  E|edit     [<messages>]                                       Edit an existing draft
  m|mail                                                        Update message from an HTTP upload and move to outbox.
    update   <messages> <<filename>                             Update message from a file or HTTP upload.
  a|attach   <messages> [<path/to/file>]                        Attach a file to a message
    unattach <mid> <atts>                                       Remove an attachment from a message
  r|reply    [all|ephemeral] <messages>                         Create reply(-all) drafts to one or more messages
  f|forward  [att|ephemeral] <messages>                         Create forwarding drafts of one or more messages
    bounce   <messages> [<emails>]                              Mail/bounce a message (to someone)
    sendmail                                                    Try to empty the outbox.

    delete   [--keep] <messages>                                Delete one or more messages.

Tags:  (use a tag as a command to display tagged messages)
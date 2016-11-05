There are three files which need to be changed to add a new tab/capability to the welcome demo:
[demo.clj](https://github.com/tiples/welcome/blob/master/src/demo.clj),
[index.cljs.hl](https://github.com/tiples/welcome/blob/master/src/index.cljs.hl) and
[welcome/demo.clj](https://github.com/tiples/welcome/blob/master/src/index.cljs.hl)

#demo.clj

Adding a namespace to the :require specification in demo.clj is all that is needed to
include a new capability in the server.

    (ns demo
       (:require [tiples.server :as tiples]
                 [welcome.demo]
                 [profile.server]
                 [contacts.demo]))

In this case, the capabilities are welcome, profile and contacts. Note that the order here is
critical, as it determines the order of the tabs on the web page.

#index.cljs.hl

Similarly, to be able to display a tab, a namespace must be added to :require in the 
index.cljs.hl file.

    (page "index.html"
          (:require
            [clojure.string :as string]
            [tiples.client :as tiples]
            [tiples.login :as login]
            [welcome.client]
            [profile.client]
            [contacts.client]))

Here again, the display logic for welcome, profile and contacts have been added.

#welcome/demo.clj

Finally, the capabilities needs to be added to the appropriate user accounts to allow those users to
access those capabilities. This is done in the welcome/demo.clj file.

    (users/add-user! "Fred" "fred" {:welcome {:full-name "Freddy Krueger"}
                                    :profile {}
                                    :contacts {}})
    (users/add-user! "Sam" "sam" {:welcome {:full-name "Sam I Am"}
                                  :profile {}
                                  :contacts {}})
    (users/add-user! "Kris" "kris" {:welcome {:full-name "Kris Kringle"}
                                    :profile {}})

In this case, everyone can access all capabilities except for Kris, who can not access contacts. (Kris is an alleged cyber bully, who has been known to threaten to expose people who got coal in their Christmas stockings.)

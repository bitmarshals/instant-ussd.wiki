
#### What are looping screens?

Looping menus are ussd screens that should be _shown severally_ depending on a `condition`. Let's assume we have a USSD flow that goes through these steps :- 

1. [SCREEN 1] Select _Register Clients_ Option
1. [SCREEN 2] _How many clients would you like to register?_ (Enter a value between 1 and 5)
1. [SCREEN 3] _Enter Client's First Name and Last Name_

Our `condition` in this case is the _number of clients we would like to register_. If we register 1 client, there will be no need to repeat/loop **SCREEN 3**. If we register 2 clients we will need to repeat/loop **SCREEN 3** two times



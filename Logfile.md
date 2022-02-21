# Logfile shows the changes

## 21 February 2022
- Selenium can now select the combobox menus "Transfer" to list all transfer. This might lead to faster loading time if we kick out other elements. 
- Data saving now move to "output" folder rather than on parent folder. 
- Autosave logfile. 

## 19 February 2022
- Implement most of the other logic. Reaches MVP. 

* **There are things that aren't implement yet, though. And there are things that might be some drawbacks**. These are: 
  * Not yet searching for more than one ancestor hierarchy. It searches for their parents, but not grandparents, yet. **This also means we didn't find all the False Positives supposed to be**. 
  * Blacklist and whitelist only for **current**, so if you run it the next time, you lose all your data stored previously. No support for ongoing storage yet. 
  * **Memory Usage** might be high if lots of data in memory. Though most probably this won't be significant if you have 16GB RAM only used up 65% (in my case) for example. 
  * **DDOS attack prevention account**: website have DDOS prevention, so some requires manual checking; however one plan to loop it back in the future. That is, after all finish, those failed are compiled into a list, then go back into the loop to continue that again, after waiting for a while (15 seconds perhaps) so browser don't think you're DDOS-ing. **But then one look at it, it seems like some account just don't have any transfer (so no money in or out, but account successfully open?), and one doesn't know why, only keys... then perhaps there may be some investigation that can investigate further on this issue.**
  * **You might encounter website loading infinitely**. Wait for it to load for 10 seconds, if it doesn't show, need human manually stop the browser from loading and the program will continue itself. There are some unknown errors with this. 

* **Updated but not (manually) tested yet** (will be available if you rerun the program, untested): 
  * Stripping of value '\n' from `list_of_account_names`. This will fix the blacklist and whitelist saving from being ugly. 
  * printing of account names for "Cannot find any transfer. Manual checking required."
  * Rather than numbers, we list their accounts which intersects, just in case they aren't actually farmers. You can check the example at `eg_blacklisted.yaml`. 

## 18 February 2022
- There's an error with "Deprecation Warning: invalid escape sequence \s" but one don't know how to solve it. Particularly, it isn't a Python sequence, but Javascript, and one have almost no knowledge of JS. 
- Initial commit with initial files. 

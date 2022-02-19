# Logfile shows the changes

## 19 February 2022
- Implement most of the other logic. Reaches MVP. 
* There are things that aren't implement yet, though. These are: 
  * Not yet searching for more than one ancestor hierarchy. It searches for their parents, but not grandparents, yet. **This also means we didn't find all the False Positives supposed to be**. 
  * Blacklist and whitelist only for **current**, so if you run it the next time, you lose all your data stored previously. No support for ongoing storage yet. 
  * **Memory Usage** might be high if lots of data. 

## 18 February 2022
- There's an error with "Deprecation Warning: invalid escape sequence \s" but one don't know how to solve it. Particularly, it isn't a Python sequence, but Javascript, and one have almost no knowledge of JS. 
- Initial commit with initial files. 

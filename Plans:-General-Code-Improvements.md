Write your comments in a way that non-code users can understand what's going on 😉

We're using logging that's localised within utils.py

If you use:
from utils import *
In any file that you want to add debugging (should be ALL! 😂)
Then you can add a variable for controlling the debugging level (as explained in utils.py), this allows you to set up debugging at various levels and makes everyone's lives a lot easier!

Current debugging methods also need to be shifted over to the logging library...
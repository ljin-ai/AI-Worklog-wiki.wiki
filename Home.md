# Evaluate USB-UART switch for USB connector debug #181
* Enable PB13 for USB UART Command `g b 13 h u s`

# Key Map

```
1111 0111 WIFI
1110 1111 SETTING
   |
SETTING
0011 1101 JUICE MAX
       |
     JUICE
0011 1010 GO! MAX UV
\/    | |
MAX   | GO!
      |
      |
      UV
1110 1110

SETTING->GO!->MAX
0010 1111 = 2F SETTING MAX
1111 1110 = FE GO!

```

# Howto retrieve tracked and untracked files from Git Stash
```
git stash save -u
git stash pop
```
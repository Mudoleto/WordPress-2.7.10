# WordPress-2.7.10

Resolution regarding the WordPress version 2.7.10 bug

## Autor 
- [@Mudoleto](https://www.github.com/Mudoleto)

## Progress

Enter the URL address that is provided to us

[![image.png](https://i.postimg.cc/pTqL7HWM/image.png)](https://postimg.cc/gXLpX1Lg)

We can see the version of WordPress you're currently working on. The GoBuster tool will be used to find out if there's anything interesting beyond this URL.

[![image.png](https://i.postimg.cc/V6VcnLsv/image.png)](https://postimg.cc/34m6HhvQ)

In a moment we can see that there is a /wp-admin.

[![image.png](https://i.postimg.cc/WbjPZKTM/image.png)](https://postimg.cc/3WL65tyR)

login and we will see.

[![image.png](https://i.postimg.cc/c4D5J5H1/image.png)](https://postimg.cc/0bwCWnDh)

so if this directory (link) is available to the users' eye, something else may be there, such as the xmlrpc.php file.

[![image.png](https://i.postimg.cc/65TfM6Ww/image.png)](https://postimg.cc/xcDmC2NF)

It is observed that it allows POST, so we can use Burpsuite to try to attack this possible vulnerability.

[![image.png](https://i.postimg.cc/vHR5trN7/image.png)](https://postimg.cc/Jtqy1kmt)

Since we have captured the page submission process with our BurpSuite, let's change some parameters to perform a POST and not a GET.

[![image.png](https://i.postimg.cc/d070fX7h/image.png)](https://postimg.cc/2qDmb07Y)

Once this is done, we launch the request and analyze the results. If we see any, we will have to analyze the situation again.

[![image.png](https://i.postimg.cc/RF9jtJzv/image.png)](https://postimg.cc/VSGGQ66h)

Well, when doing it it doesn't show anything, just the message that isn't very helpful, so going back to the beginning, we can see that it tells us that it works with version 2.7.10, searching in the exploit database for something that might help, we find a python script that performs the file search process, there is one

[![image.png](https://i.postimg.cc/QCPDcNbS/image.png)](https://postimg.cc/xNKB22Bb)

It is downloaded and read how to use it, we give it the information of the target machine, the desired file and the number of directories you want the file to search, showing the flag at the end

[![image.png](https://i.postimg.cc/2jP8qTKY/image.png)](https://postimg.cc/nMGtgKxS)
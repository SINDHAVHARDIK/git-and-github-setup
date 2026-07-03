# git-and-github-setup For All laptop and desktop
1. Install git --> https://git-scm.com/install/windows<br>
2. Add Your Config into Git<br>
3. Open Git Bash Into Computer<br>
4. Paste Below CMD:<br>
   git config --global --unset user.name<br>
   git config -global --unset user.email<br>
   git config --global user.name "SINDHAVHARDIK"<br>
   git config --global user.gmail "sindhavrohit882@gmail.com""<br>
5. check your git config (paste below cmd into gitbash)
git config --list
6. Check your email and username in given output
7. create a project folder into computer (ex. News-Website)
8. join your folder with github
9. go to Github Website (login first)
10. Create a New Repo (check for new btn into dashboard - green color btn)
11. Give a Name to Repo (ex. News-Website)
12. Click botton --> create a Repo (green botton)
13. find the link that start with --> git remote add origin --> Copy that whole line
14. open your vs code --> open terminal (check the menu click the option terminal --> new terminal) --> first check last words (ex. /News-Website>)
15. paste the copy link(repo link) --> close the terminal
16. create files, edit files, delete files into your folder
17. open terminal and give below cmd one by one:
    git add .
    git commit -m "give a msg"
    git push origin main (main --> branch name {check your working brach first and after tha t write the branch name})
18. repeat the cycle
    edit files --> git add . --> git commit -m "give a msg" --> git push origin main --> edit files

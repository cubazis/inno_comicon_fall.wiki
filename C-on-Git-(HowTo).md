1. Create new C99 project in Clion
2. Create a new repository on GitHub
___

Let's imagine that your repository has URL like that
`https://github.com/MY_NAME/my_c_project/`
___
3. Create a new file named  README.md and add first string "# My " in it
```
	echo "# My awesome C Project in Git" >> README.md
```
4. Create file .gitignore
5. Add into git [.gitignore](https://github.com/cubazis/inno_ansic_spring/blob/master/.gitignore) necessary strings
6. Add main.c (if it hasn't been created)
7. `git init`
8. Check by `git status` (.idea has to be removed from untracked)
9. `git add .`
10. `git commit -m "Lost commit"`
11. `git remote add origin git@github.com:MY_NAME/my_c_project.git`
12. `git remote set-url origin git@github.com:MY_NAME/my_c_project.git`
13. `git remote -v`
14. `git push origin master`

Be careful. Don't just copy commands. Change `MY_NAME` to your alias on github, change `my_c_project` to your project name.
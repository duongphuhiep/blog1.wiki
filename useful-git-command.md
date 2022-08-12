# Rebase from a commit X to commit Y

![image](https://user-images.githubusercontent.com/1638594/184332048-0759da2d-3d2d-45eb-b46c-30e687d09d1e.png)

git rebase --onto master server client

![image](https://user-images.githubusercontent.com/1638594/184332296-c48093e0-a8ca-4d1f-87fd-3577e73707c5.png)

=> git rebase --onto master [X Y)

# cherry-pick + squash multiple commits

```
git cheerry-pick -n A B C
git cheerry-pick -n A..B   (A is excluded)
```
(the squash is not committed you have to `git commit` yourself)

# Move branch around

git branch -f 


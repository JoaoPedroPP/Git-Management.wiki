The main GitHub Commands.

1. [Repository creation](repository-creation)
2. [Org's repository creation](org's-repository-creation)
3. [Private repository creation](private-repository-creation)
4. [Auto init repository creation](auto-init-repository-creation)
5. [Repository deletion](repository-deletion)
6. [Org's repository deletion](org's-repository-deletion)
7. [Repository archiving](repository-archiving)
8. [Org's repository archiving](org's-repository-archiving)
9. [Repository's description update](repository's-description-update)
10. [Repository's visibility update public to private](repository's-visibility-update-public-to-private)
11. [Repository's visibility update private to public](repository's-visibility-update-private-to-public)
12. [Create Pull Request](create-pull-request)
13. [List Pull Request](list-pull-request)
13. [Merge Pull Request](merge-pull-request)
14. [Looking for help](looking-for-help)

#### Repository creation
```sh
gitmgt github create -n awesome_repository_name
```
or
```sh
gitmgt create -n awesome_repository_name
```

#### Org's repository creation
```sh
gitmgt github create -o org_name -n awesome_repository_name
```

#### Private repository creation
```sh
gitmgt github create -n awesome_repository_name -p
```

#### Auto init repository creation
```sh
gitmgt github create -n awesome_repository_name -i
```

#### Repository deletion
```sh
gitmgt delete -n awesome_repository_name
```

#### Org's repository deletion
```sh
gitmgt delete -o org_name -n awesome_repository_name
```

#### Repository archiving
```sh
gitmgt archive -n awesome_repository_name
```

#### Org's repository archiving
```sh
gitmgt archive -o org_name -n awesome_repository_name
```

#### Repository's description update
```sh
gitmgt update -n awesome_repository_name -d "update awesome description od the repo"
```

#### Repository's visibility update public to private
```sh
gitmgt update -n awesome_repository_name -i
```

#### Repository's visibility update private to public
```sh
gitmgt update -n awesome_repository_name
```

#### Create Pull Request
```sh
gitmgt github pullrequest -n awesome_repository_name -H head_branch -B base_branch -T "Title of the Pull Request" -b "Body message of the Pull Request"
```

#### List Pull Request
```sh
gitmgt github listpr -n awesome_repository_name [-s all|open|close]
```

#### Merge Pull Request
```sh
gitmgt github merge -n awesome_repository_name -N pullrequest_number -M merge_method merge|squash|rebase
```

#### Looking for help
```sh
gitmgt --help
```
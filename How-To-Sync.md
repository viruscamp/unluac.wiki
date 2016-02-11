install git Mercurial

install git-hg from https://github.com/cosmin/git-hg

Init work dir
```sh
git-hg clone http://hg.code.sf.net/p/unluac/hgcode unluac
cd unluac
git remote add origin https://github.com/viruscamp/unluac.git
git push --set-upstream origin master
```

Sync github repository with gh
```sh
git-hg pull
git push origin master
```

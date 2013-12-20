mvn clean install -Prelease'
mvn versions:display-dependency-updates
mvn versions:display-plugin-updates
mvn package -Dmaven.test.skip=true -DdownloadSources=true -DdownloadJavadocs=true
mvn integration-test -PintegrationTest

ls -A | egrep '^\.'
find . -name .svn -print0 | xargs -0 rm -r
find . -name .git -print0 | xargs -0 rm -r
mvn archetype:generate
mvn help:describe -Dcmd=package

git shortlog -s -n
git shortlog -s -n | wc -l
find . -type f -print | grep -v -E .git | wc -l
git log --pretty=oneline | wc -l
git log --pretty=oneline  --author=przodownikR1@gmail.com | wc -l
find /home/przodownik/sts3.2.0/PayByNet -name "*app*.xml" -print | xargs grep "camel"
find /home/przodownik/sts3.2.0/PayByNet -name 'application*'
find . -type f -name "*html"
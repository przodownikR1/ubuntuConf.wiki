mvn clean install -Prelease'
mvn versions:display-dependency-updates
mvn versions:display-plugin-updates
mvn package -Dmaven.test.skip=true -DdownloadSources=true -DdownloadJavadocs=true <br/>
mvn integration-test -PintegrationTest<br/>

ls -A | egrep '^\.' <br/>
find . -name .svn -print0 | xargs -0 rm -r <br/>
find . -name .git -print0 | xargs -0 rm -r <br/>
mvn archetype:generate <br/>
mvn help:describe -Dcmd=package <br/>

git shortlog -s -n <br/>
git shortlog -s -n | wc -l <br/>
find . -type f -print | grep -v -E .git | wc -l <br/>
git log --pretty=oneline | wc -l <br/>
git log --pretty=oneline  --author=przodownikR1@gmail.com | wc -l <br/>
find /home/przodownik/sts3.2.0/PayByNet -name "*app*.xml" -print | xargs grep "camel" <br/>
find /home/przodownik/sts3.2.0/PayByNet -name 'application*' <br/>
find . -type f -name "*html" <br/>
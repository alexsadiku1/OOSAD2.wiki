Lab 1 OOSAD2

Configuring email and username to create link between command line and repo.

git config --global user.email "asadiku1@hotmail.com"
git config --global user.name "alexsadiku1"

Cloning repository so they are linked instructions.

git clone https://github.com/alexsadiku1/OOSAD2.git
cd OOSAD2/
mkdir week1
cd week1
touch script.sh
cd ..
git add -A
git commit -a
git push origin master


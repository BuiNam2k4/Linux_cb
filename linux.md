# Bai 1:
cd home
mkdir dev-practice
cd dev-practice
mkdir backend
mkdir frontend
mkdir scripts
cd backend
touch app.log
touch config.txt
touch README.md
cd ..
cd frontend
touch package.json
touch note.txt
cd ..
cd scripts
touch deploy.sh
# bai 2:
cd backend
mv README.md guide.md
cp config.txt config.backend.txt
rm -rf config.backup.txt
touch error.log
# bai3
cd backend
nano app.log
cltr + 0 -> Enter : Luu dong file
cat app.log
head -n 2 app.log
tail -n 2 app.log
grep -i "ERROR" app.log

# bai 4:
cd backend
find -name "*.txt"
find -name "*.log"
grep -i "package.json"
grep -rin "port" .
# tìm tất cả file có chữ "port" trong thư mục đang đứng hiện tại

# bai 5:
Cai dat cong cu
# bai 6:
hostname
whoami
free -h

# bai 7:
ping google.com
curl hotrodoan.vn
ss -tuln
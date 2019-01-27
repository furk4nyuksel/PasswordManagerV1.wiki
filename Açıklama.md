Öncelikle Projenin amacı lokal olarak tutulan şifreleri gösteren bir araç 

Windows Form  C# .Net 4.7.1 İle Yazıldı .

ilk olarak bir üyelik oluşuturup daha sonra o üyelik üzerinden kayıt olduğunuz site adı kullanıcı adı ve şifreleri kaydeden ve bir listeye basan bir uygulama 

Normal Oluşturduğunuz üyeliklerin  şifreleri hashlenir
***


3 Adet Katman Kullanıldı Data,Bus,WinUI(Proje Katmanı)
Data da EntityModeli Bulunmakta

Bus'da veribanıdaki işlemleri yönetiyorum insert update delete

WinUI'da ise genel uygulama ayaklanıyor 
***
DataBase Kodları

OOB Singleton Desing Pattern Kullanılmıştır
create database PasswordManager

 Use PasswordManager
create table AppUser(UserId int identity primary key, UserName nvarchar(50),Password nvarchar(max),Email nvarchar(100),IsActive bit,IsDeleted bit)



create table PasswordManager(PasswordManagerId int identity primary key ,SiteName nvarchar(100),UserId int references AppUser(UserId),UserName nvarchar(100),Password nvarchar(max),IsActive bit,IsDeleted bit )

***

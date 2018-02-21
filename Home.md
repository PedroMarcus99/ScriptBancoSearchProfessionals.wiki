use matrix; 

create table Profissao
(
 id int primary key identity not null, 
 tipoProfissao nvarchar(200), 
);

create table Profissional(
	id int primary key identity not null, 
	nome nvarchar(200), 
	identificador_RG nvarchar(20), 
	identificador_CPF nvarchar(25), 
	dataNascimento date, 
	servicoPrestado nvarchar(200),
	UF nvarchar(200), 
	CEP nvarchar(20), 
	email nvarchar(200), 
	decricao nvarchar(1000), 
	precoServico decimal(18,2), 
	KmDisposicao decimal(18,3),  
	IdProfissao int foreign key references Profissao(id)
);  

--select * from Profissional;

create table Cliente(
id int primary key identity not null, 
nome nvarchar(200) not null, 
dataNascimento date, 
numeroCartao nvarchar(100) null, 
cvvCartao nvarchar(10) null, 
identificador_CPF nvarchar(25), 
identificador_RG nvarchar(20),
UF nvarchar (200) not null, 
email nvarchar (200) not null, 
CEP nvarchar (20) not null,  
);  

 create table HistoricoCliente(
 id int primary key identity not null,
 idProfissional int foreign key References Profissional (id),
 idCliente int foreign key References Cliente(id), 
 avaliacaoProfissional int null, 
 descricaoAvalicao nvarchar(1000) null  
 ); 
 

drop table HistoricoCliente

 create table HistoricoProfissional(
 id int primary key identity not null,
 idProfissional int foreign key References Profissional (id),
 idCliente int foreign key References Cliente(id), 
 avaliacaoCliente int null, 
 descricaoAvalicao nvarchar(1000) null  
 );
 
 
 create table Error_Log(
 id int primary key identity not null, 
 descricaoErro nvarchar(1000),
 dataErro date 
 );

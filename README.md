create database if not exists loja;
use loja;

create table if not exists Estoque(
	EstoqueID int primary key auto_increment,
    ProdutoID int,
    FornecedorID int,
    Quantidade int not null,
    DataEntrada date not null,
    foreign key (ProdutoID) references Produtos(ProdutoID),
	foreign key (FornecedorID) references Fornecedores(FornecedorID)
);

create table if not exists Produtos(
	ProdutoID int primary key auto_increment,
    nome varchar(100) not null,
    preco decimal(5,2) not null
);

create table if not exists Fornecedores(
	FornecedorID int primary key auto_increment,
    nome varchar(150) not null
);

insert into Estoque (ProdutoID, FornecedorID, Quantidade, DataEntrada)
values 
('1','1',50,curdate()),
('2','2',10,curdate()),
('3','3',40,curdate());

select dataEntrada, SUM(Quantidade)
from Estoque
group by dataEntrada
order by dataEntrada desc;

select p.ProdutoID, p.nome as Produto, e.Quantidade, e.DataEntrada
from Produtos p
left join Estoque e on p.ProdutoID = e.ProdutoID

union 

select p.ProdutoID, p.nome as Produto, e.Quantidade, e.DataEntrada
from Produtos p
left join Estoque e on p.ProdutoID = e.ProdutoID;

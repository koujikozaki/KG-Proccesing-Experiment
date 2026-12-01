# https://query-next.wikidata.org/ で実行するクエリ例
> **【WikidataのSPARQLエンドポイントの変更について】**  
> Wikidataの公式サイトにて，Wikidata Query Service（WDQS）のバックエンドを **Blazegraph から QLever に移行** することが発表されている．  
> - 新しいエンドポイント（v2）https://query-next.wikidata.org/ は **2026年11月23日** から利用できる．  
> - 従来のエンドポイント（v1）https://query.wikidata.org/ も **2027年6月まで** は利用できるが，**2027年2月頃から性能が低下** する予定．また，旧URLはいずれ新URLへ転送（リダイレクト）される予定．  
> - 移行の目的は，Wikidataのデータ量の増加に対応し，検索サービスの安定性・性能・持続性を高めること．  
> - 新しいエンドポイントも同じSPARQLで検索できるが，SPARQL 1.1 の標準に厳密に従うため，Blazegraph独自の機能（`wikibase:mwapi` など）を使うクエリは書き換えが必要な場合がある．なお，本演習で使っているラベル取得（`SERVICE wikibase:label`）は書き換え不要．  
>
> 詳細は公式サイトを参照．  
> - [WDQS backend update（移行の概要・スケジュール）](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/WDQS_backend_update)  
> - [Migration Guide（クエリの書き換え方法）](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/WDQS_backend_update/Migrate)  

## クエリ例１：都道府県の一覧を取得するSPARQLクエリの例．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?item ?itemLabel 
WHERE{
?item wdt:P31 wd:Q50337. 
SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```
## クエリ例１の補足：「分類階層」を含めたSPARQLクエリの例（博物館の一覧）．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?item ?itemLabel 
WHERE{
?item wdt:P31/wdt:P279* wd:Q33506. 
SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```
「wdt:P31」の代わりに「wdt:P31/wdt:P279*」を使うと分類階層を含めた一覧が取得できる．

## クエリ例２：日本の映画監督を取得するクエリ．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?item ?itemLabel 
WHERE{
?item wdt:P31 wd:Q5.
?item wdt:P27 wd:Q17. 
?item wdt:P106 wd:Q2526255. 
SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```
## クエリ例３：「分類の種類（例：果物）」の一覧を取得するクエリ．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?item ?itemLabel 
WHERE{
?item wdt:P279* wd:Q3314483. 
SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```
## クエリ例１の参考：「都道府県」の一覧を「別名」を含めて取得するクエリ．
```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?item ?itemLabel 
WHERE{
?item wdt:P31 wd:Q50337. 
?item rdfs:label|skos:altLabel ?itemLabel.
FILTER(lang(?itemLabel)="ja")
}
```
## クエリ例４：大阪府の都道府県の県庁所在地を取得する．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
	   
SELECT DISTINCT ?o ?oLabel
WHERE { 
wd:Q122723 wdt:P36 ?o.
SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```
## クエリ例５：大阪府の情報を複数まとめて取得する【別クエリ１】．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

select DISTINCT ?p ?o ?oLabel 
{ wd:Q122723 ?p ?o.
 FILTER(?p=wdt:P36
       || ?p=wdt:P6 )
  SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```
## クエリ例６：大阪府の情報を複数まとめて取得する【別クエリ２】．
```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>

select DISTINCT ?o ?oLabel ?prop ?propLabel
{ wd:Q122723 ?p ?o.
 FILTER(?p=wdt:P36
       || ?p=wdt:P6 )
 ?prop wikibase:directClaim ?p.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "ja,en". }
}
```


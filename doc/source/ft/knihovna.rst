.. _ws_ft_knihovna:

---------------------
Použití Java knihovny
---------------------

Implementace klienta i serveru je dostupná jako Java knihovna
``com.lightcomp.ft:file-transfer``.

.. code-block:: xml

  <dependency>
    <groupId>com.lightcomp.ft</groupId>
    <artifactId>file-transfer</artifactId>
    <version>2.2</version>
  </dependency>


Požadavky
---------

=================== ==============================================
Položka             Požadavek
=================== ==============================================
Java                17 nebo novější
Apache CXF          4.1.x (Jakarta EE 10)
Spring Boot         3.4 nebo novější verze řady 3.x (je-li použit)
=================== ==============================================

Všechny artefakty ``org.apache.cxf`` v aplikaci musí mít stejnou verzi.
Smíšené verze CXF (např. starter CXF 4.0.x vedle knihovny s CXF 4.1.x)
vedou k chybám za běhu, typicky ``NoSuchMethodError``. Verzi lze sjednotit
importem ``org.apache.cxf:cxf-bom`` do ``dependencyManagement``.


Závislosti, které knihovna nepřináší
------------------------------------

Knihovna závisí pouze na ``slf4j-api``. Implementaci logování (binding SLF4J)
si volí aplikace, např. Logback ve Spring Boot.

Knihovna nepřináší samostatný HTTP server. Server se publikuje na sběrnici
CXF aplikace, typicky pod ``CXFServlet``:

.. code-block:: java

  EndpointImpl ep = server.getEndpointFactory().createCxf(bus);
  ep.publish("/ft");

Samostatný server, který publikuje na absolutní URL
(např. ``ep.publish("http://localhost:8080/ft")``), potřebuje na své classpath
navíc:

* transport ``org.apache.cxf:cxf-rt-transports-http-jetty`` ve stejné verzi
  jako ostatní artefakty CXF,
* binding SLF4J, např. ``org.slf4j:slf4j-reload4j``.

Totéž platí pro ukázkový server ``com.lightcomp.ft.simple.FileTransferServer``.
Ukázkový klient ``com.lightcomp.ft.simple.FileTransferClient`` potřebuje
jen binding SLF4J, aby vypisoval log.


Velikost rámce
--------------

Každý rámec se přenáší jako jedna příloha MTOM. Od verze 4.1.8 CXF odmítá
přílohy větší než 50 MB, pokud aplikace nenastaví vlastnost
``attachment-max-size``. Výchozí velikost rámce (``maxFrameSize``
v ``ClientConfig`` a ``ServerConfig``) je 10 MiB, tedy pod tímto limitem.
Velikost rámce proto nenastavujte nad 50 MB.

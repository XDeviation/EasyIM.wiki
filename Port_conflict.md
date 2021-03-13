- Put the statement on line 103 of Read_Main.cpp
`serv_addr.sin_port = htons (19198);`
The port in (19198) is changed to an idle port

- Or put line 121 of Read_Main.cpp
`my_addr.sin_port = htons (10086); and line 116 of Print_Main.cpp
`serv_addr.sin_port = htons (10086);`
The port in (10086) is changed to an idle port
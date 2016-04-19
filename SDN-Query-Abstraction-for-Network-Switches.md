Welcome to the SDN Query Abstraction for Network Switches as Distributed Databases.
Flow Table
A flow table consists of follow entries.
Match Fields, Priority, Counters, Instructions. Timeouts and Cookie
We have taken Match Fields, Priority, Instructions, and Timeouts that can be written as table as;
Table name “OF_table”
Switch_Port|MAC_src|MAC_dst|Eth_type|VLAN_ID|VLAN_priority|IP_Src|IP_Dst|IP_Prot|IP_tos|TCP_sport	TCP_dport|Action|idle_timeout|hard_timeout|Priority
You can use SQL to write in this table. For executing SQL query you have to store it in a string variable like “sql_query” and then to execute this query send this variable to sql_flow() function ;
sql_query = "INSERT INTO OF_table(Action) VALUES ('flood')" 
sql_flow(event,sql_query)
For inserting values from a program the query string can be written as;
sql_query = """INSERT INTO OF_table (MAC_src, MAC_dst, Action, priority) VALUES ('  """+ token.pop(1)+"""  ' , '  """+token.pop(1)+"""  ', 'drop' , '20' )"""
sql_flow(event,sql_query)
You can set any of the fields given in the table by using SQL query like above

For Openflow you can help can be taken from;
msg = of.ofp_flow_mod()
msg.priority = 20
msg.actions.append(of.ofp_action_output(port=of.OFPP_NONE))
match = of.ofp_match()
match.dl_src = EthAddr(token.pop(1))
match.dl_dst = EthAddr(token.pop(1))
msg.match = match
event.connection.send(msg)
 

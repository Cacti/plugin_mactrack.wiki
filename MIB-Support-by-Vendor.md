# Cabletron System

[Deprecated](https://en.wikipedia.org/wiki/Cabletron_Systems)

Information is NOT accurate
## get_cabletron_switch_ports

OID | MIB
--- | ---
1.3.6.1.4.1.52.4.2.4.2.1.1.1.1.1.1.1 | CTRON-SFPS-ESYS-MIB
1.3.6.1.4.1.52.4.2.4.2.2.3.6.1.1.6 | CTRON-SFPS-ESYS-MIB
1.3.6.1.4.1.52.4.2.4.2.2.3.6.1.1.8 | CTRON-SFPS-ESYS-MIB

## get_base_sfps_ports

OID | MIB
--- | ---
1.3.6.1.4.1.52.4.1.1.1.4.1.1.4.0 | CTRON-REMOTE-ACCESS-MIB
1.3.6.1.4.1.52.4.1.1.1.4.1.1.5.0 | CTRON-REMOTE-ACCESS-MIB

# Cisco functions

Cisco functions make use of several standard MIBs like BRIDGE-MIB or IF-MIB but they also make use of Cisco MIBs as described below.

If you are having issues

## get_catalyst_dot1dTpFdbEntry_ports

OID | MIB Name
--- | ---
1.3.6.1.4.1.9.9.46.1.3.1.1.2 | CISCO-VTP-MIB
1.3.6.1.4.1.9.9.46.1.3.1.1.4 | CISCO-VTP-MIB
1.3.6.1.4.1.9.9.46.1.6.1.1.14 | CISCO-VTP-MIB
1.3.6.1.2.1.2.2.1.1 | IF-MIB
1.3.6.1.4.1.9.9.87.1.4.1.1.37 | CISCO-C2900-MIB
1.3.6.1.4.1.9.9.68.1.5.1.1.1 | CISCO-VLAN-MEMBERSHIP-MIB
1.3.6.1.4.1.9.5.1.4.1.1.4 | CISCO-STACK-MIB
1.3.6.1.4.1.9.5.1.9.3.1.8 | CISCO-STACK-MIB
1.3.6.1.2.1.17.1.2.0 | BRIDGE-MIB
1.3.6.1.2.1.17.1.4.1.2 | BRIDGE-MIB

## get_IOS_dot1dTpFdbEntry_ports

OID | MIB Name
--- | ---
1.3.6.1.4.1.9.9.46.1.3.1.1.2 | CISCO-VTP-MIB
1.3.6.1.4.1.9.9.46.1.3.1.1.4 | CISCO-VTP-MIB
1.3.6.1.4.1.9.9.46.1.6.1.1.14 | CISCO-VTP-MIB
1.3.6.1.2.1.2.2.1.1 | IF-MIB
1.3.6.1.4.1.9.9.87.1.4.1.1.37 | CISCO-C2900-MIB
1.3.6.1.4.1.9.9.68.1.5.1.1.1 | CISCO-VLAN-MEMBERSHIP-MIB
1.3.6.1.2.1.17.1.2.0 | BRIDGE-MIB
1.3.6.1.2.1.17.1.4.1.2 | BRIDGE-MIB

## get_cisco_dhcpsnooping_table

OID | MIB Name
--- | ---
1.3.6.1.4.1.9.9.380.1.4.1.1.5 | CISCO-DHCP-SNOOPING-MIB
1.3.6.1.4.1.9.9.46.1.3.1.1.2 | CISCO-VTP-MIB
1.3.6.1.4.1.9.9.46.1.3.1.1.4 | CISCO-VTP-MIB
1.3.6.1.4.1.9.9.380.1.4.1.1.4 | CISCO-DHCP-SNOOPING-MIB
1.3.6.1.2.1.17.4.3.1.1 | BRIDGE-MIB

## get_cisco_dot1x_table

OID | Object name | MIB Name
--- | --- | ---
1.3.6.1.4.1.9.9.656.1.4.1.1.10 | cafSessionAuthUserName | CISCO-AUTH-FRAMEWORK-MIB
1.3.6.1.4.1.9.9.656.1.4.1.1.2 | cafSessionClientMacAddress | CISCO-AUTH-FRAMEWORK-MIB
1.3.6.1.4.1.9.9.656.1.4.1.1.4 | cafSessionClientAddress | CISCO-AUTH-FRAMEWORK-MIB
1.3.6.1.4.1.9.9.656.1.4.1.1.6 | cafSessionDomain | CISCO-AUTH-FRAMEWORK-MIB
1.3.6.1.4.1.9.9.656.1.4.1.1.5 | cafSessionStatus | CISCO-AUTH-FRAMEWORK-MIB
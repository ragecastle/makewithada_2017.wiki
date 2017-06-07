## Hub
 - Name
 - Device List

## Device
 - Name
 - State Group 

## Device List
 - Device
 - Previous Device
 - Next Device

## State Group
 - Name
 - State List
 - Current State
 - Previous State Group
 - Next State Group

## State List
 - Vector of State Name indexed by Natural*  
\* Maybe replace with HashTable (Integer, Name)

## State Name
 - Subtype String (1 .. 80)

## Functions
 - Create (Name) return Hub
 - Create (Name) return Device
 - Create (Name) return State Group

## Procedures
 - Add_Device (Hub, Device)
 - Add_State_Group (Device, State Group)
 - Add_State (State Group, State Name)
 - Get_Current_State (Device, State Group Name)
 - Set_Current_State (Device, State Group Name, State Name)
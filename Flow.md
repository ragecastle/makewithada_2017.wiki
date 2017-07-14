# Hub Design

## Initialize
 - Create Hub
 - Load all Devices in configuration file
## Execute
 - Listen for Updates
   - Read Update message
   - Update Current State of State Groups for the Device
 - Listen for User Input
   - Create Command message
   - Send Command to Device

# Device Design

## Initialize
 - Create Device
 - Load all State Groups
 - Load all Action Groups

## Execute
 - Listen for Commands
   - Read Command message
   - Execute Command
   - Update Current State of State Group
     - Create Update message
     - Send Update message

# Message Design

## Listen
 - Inputs
   - Handler_Procedure (Message_Type)
 - Execute
   - Unpack message
   - Check Checksum
   - Check Header
     - Translate JSON to Message_Type
     - Pass Message_Type to Handler

## Talk
 - Generic?
   - Message Type

### Talk_Register_Device
 - Inputs
   - Access_Device_Type
 - Execute
   - Parse Access_Device_Type to JSON
   - Create Header
   - Add JSON to Body
   - Create Checksum

### Talk_Register_Hub
 - Inputs
   - Access_Hub_Type
 - Execute
   - Parse Access_Hub_Type to JSON
   - Create Header
   - Add JSON to Body
   - Create Checksum

### Talk_Update
 - Inputs
   - Access_Device_Type
   - State_Group
   - Current_State
 - Execute
   - Parse Inputs to JSON
   - Create Header
   - Add JSON to Body
   - Create Checksum

### Talk_Command
 - Inputs
   - Access_Device_Type
   - Action_Group
   - Current_Action
 - Execute
   - Parse Inputs to JSON
   - Create_Header
   - Add JSON to Body
   - Create Checksum


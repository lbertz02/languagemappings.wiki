# Conversion Notes

## Word Table Conversion of 3GPP Documents

### Process for TS 29.274 (f30 used here)
Table Conversion Processes

For the Message Types table
1. Before the Table title, add <MessageTypes>
2. Convert to Text (Table Tools > Layout > Convert To Text.  Use the option 'Other' and the pipe '|' as the delimiter.
3. At the end of this table add </MessageTypes>

For Request, Response and IE
1. Before the Table, add <Request _name_>, <Response _name_> or <IE _name_> as appropriate.
2. Delete the Condition/Comments Column.
3. Convert to Text (Table Tools > Layout > Convert To Text.  Use the option 'Other' and the pipe '|' as the delimiter.
4. At the end of this table add </Request>, </Response> or </IE> as appropriate.


Limits
the use of "list of XXX" in forward relocation response is tricky.
mm_context in the ies had to also be custom built.  It really does not follow a pattern.
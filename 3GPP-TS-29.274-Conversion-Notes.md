# Conversion Notes

## Word Conversion of GTP TS 29.274 Documents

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

###Process used for f40 (VBA on Mac)
IEs or Tables are highlighted.  The macro is then ran.  Resulting text is copied and converted.  Converting one at a time is advised. 

Some substituions (search / replace) are still used:
1. '-' => underscore as many languages cannot have '-' in the name or type
2. '/' => removed or replaced by underscore with no consistency really
3. single quote followed by s "'s" => removed

Unsupported via automation
1. Several of the IEs and messages must be hand converted when using lists.
2. Many IEs had to be customized
3. NONE of the length / presence information in the IE format

Limits
1. the use of "list of XXX" in forward relocation response is tricky.
2. mm_context in the ies had to also be custom built.  It really does not follow a pattern.
3. the automation and generation of IE specific subtypes in messages was not supported.

Observations 
1. 85% of the message to YANG generation can be automate.
2. 75% of the IE information can be generated but ~ 1/3rd (or 25%) of the information needed to be reworked.  This is due to the fact that the IE format inter-mixes format and example in an attempt to convey information in one table.   
3. NONE of the length / presence information in the IE format ingest was supported.  It becomes terribly complex and often wrong.   

Recommendations
1. Although less formats than Diameter, GTP's use of tables is akin to RADIUS and much more difficult to automate.  A language format or an appendix with a format is required.
2. YANG's medium as an information model does not mix well at all with GTP's positional / instance format.  The workaround was the introduction of numerous extensions.  However, it must be noted that it could be done with the use of extensions.
3. GTP's IE format is consistent but the intermixing of example/format is prohibitive to verification and generation.
4. More of the format can be automated (maybe %5) but it would be better to take an approach that eliminates the table design altogether.  
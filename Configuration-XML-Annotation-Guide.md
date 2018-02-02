This feature allows you to specify annotations that logically apply to either the entire document or to certain set of operations. The configuration XML is handcrafted (NOT generated from Visual Studio built) and follows the format shown below.

```xml
<?xml version="1.0"?>
<configuration>
  <document>
    <variant>
      <name>swagger</name>
      <options>
        <option security="sg1" version="V2">Group1</option>
        <option security="sgnotexist" version="V2">Group2</option>
      </options>
    </variant>
  </document>
  <operation>
    <annotation>
      <param name="SampleAddedHeaderParam" required="false" cref="T:System.String" in="header">Added Header Param.</param>
    </annotation>
  </operation>
</configuration>
```
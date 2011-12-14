# Defining a System Action

<b>defineSystemAction(<em>name</em>, <em>callback</em>)</b>

<b>defineSystemAction(<em>request</em>, <em>response</em>,
<em>options</em>)</b>

This functions works like <tt>defineAction</tt> but defines a system
action instead of a user action. A system action is only available in
the administration interface and the access path is
<tt>/\_action/name</tt>.

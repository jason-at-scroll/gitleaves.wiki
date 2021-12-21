
## {{ month }}

{% for name in monthly_leave_names %}

### {{ name }}  

{% for date in monthly_leave_dates %}  
{{ date }}  
{% endfor %}  

{% endfor %}

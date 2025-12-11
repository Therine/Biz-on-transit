This is a project to discover the names, phone numbers, websites, email addresses of all of the businesses on relevant bus transit route of the Metro Transit service in the Minneapolis-St Paul MSA. This is an effort to find work for my sister who lives in NE Minneapolis in Audoban Park and does not have access to a personal car. 

Revelant transit routes:
* 4
* 10
* 32

I'll start with these 3 go from there. 

I'm going to need the geospatial files of the transit routes from Metropolitan Council and I'm going to need a dataset of businesses with addresses that I can convert to coordinate points. 

I just requested MN businesses data in bulk from the MN Secretary of State. They allow non-commercial uses by journalists, researchers, etc. 

So we just need to geocode the addresses, put an offset of about 1/4 of a mile on the transit routes and create a overlay of the offset transit line. 


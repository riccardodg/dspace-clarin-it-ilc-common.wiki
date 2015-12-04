#HOW-TO migrate the LINDAT common theme to CLARIN.ILC
<p>This wiki helps in migrating LINDAT Common theme to ILC.</p>
For license issues and other specific technical details related to LINDAT common theme, please see the [wiki] (https://github.com/riccardodg/dspace-clarin-it-ilc-common/wiki).

#Prerequisites
Perform the following tasks:
* Fork the original [LINDAT common theme] (https://github.com/ufal/lindat-common.git);
* Clone: git clone https://github.com/riccardodg/dspace-clarin-it-ilc-common.git --branch releases DIR_THEME
where DIR_THEME is the value of the property lr.common.theme in local.properties file, as [here] (https://github.com/ufal/lindat-dspace/wiki).

#How the menu(s) should look like
CLARIN.ILC is the portal of the C-CENTER (aiming for B) hosted by ILC. Logos should reflect this relations:
* a logo pointing to clarin.eu (ERIC)
* a logo pointing to clarin-it.it (NATIONAL CONSORTIUM)
* a logo pointing to clarin.ilc (LOCAL PORTAL)

##Structure of the header
<p>This section describes changes to perform oh header*.htm</p>
* Edit header.htm
* Add the logos
* Menu items order clarin-it, services, events, about, clarin.ilc, clarin.eu
* Copy the menu content on header-service

##Structure of the footer
<p>This section describes changes to perform oh footer*.htm</p>
* Edit footer.htm
* Make substantial changes, upon agreement
* Copy the menu content on footer-service

##Create a it directory
* mkdir it
* copy header*
* copy footer*

##CSS
<p>Identify your new class with the prefix ilc. This name convention follows the rule of LINDAT.</p>
 Use [this (duri.me)] (http://duri.me/) for rendering logos in base64.

* Create class ilc-clarin-logo (logo pointing to the CLARIN.ILC portal)
* Create class ilc-logo (logo pointing to ILC)
* Create class ilc-clarin-it-logo (logo pointing to the CLARIN-IT portal)

##IMAGES
* Define the logos and call them as the CSS classes
* Copy the new images under the main theme, usually dspace-xmlui/src/main/webapp/themes/UFAL/images/lindat





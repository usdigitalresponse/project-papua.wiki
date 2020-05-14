[**HOME**](Home) » [**TECHNICAL DOCUMENTATION**](papua-technical-documentation) » [**Design Overview**](design-overview) 

# Design Overview
PAPUA places the user at the center of design decisions. This section covers the processes and reasoning behind the 
application's look and feel.

## Accessibility
When a private company designs an app, they focus on a specific target audience. When government designs an app, the 
audience is every citizen - excluding users from design considerations is tantamount to denying access to critical services.
PAPUA's design is centered around providing easy access to the most users possible. 

While many existing design systems were considered for implementation, the team ultimately decided upon Grommet, a React framework that was built from the ground up to be WCAG 2.0 compliant. The color palette was carefully considered and constrained to a minimal set with ample contrast to support people who may experience colorblindness in the form of protanopia, deuteranopia, or tritanopia. 
![images/papua-color-palette.png](file:///Users/dylan.kim/Desktop/USDA%20Papua/Covid%20Final/Papua%20Color%20Palette.png)

Sizing of typography, and UI were slightly magnified from standard practice to provide better readability, as well as easier touch/click targets. Component states for all functional UI utilized across the form were also specced out to provide clearer affordances as well as support keyboard accessibility.

## Mobile-ready
We've found that over 50% of users access government websites from their mobile devices. Many government websites are not designed
with this kind of browsing in mind. PAPUA works well no matter how you're using it!
[[images/mobile-responsive-highlight-shot.png]]

## Understandable
A lot of unemployment forms we reviewed shared a common flaw - they're very confusing! PAPUA's clears up the interface: 
- form sections flow logically from one to another
- a progress bar helps the user understand how long it will take to finish
- conditional questions are hidden to cut down on the clutter

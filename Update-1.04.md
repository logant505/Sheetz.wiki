# Main Features
1. Added Layouts component to src/app 
2. Generated 6 new components into src/app/layouts
* homepage
* search
* bio
* kids
* scrip
* communities
3. Updated app-routing.module.ts by importing in the new layout components, and adding pathways to each in the const Routes method for easy navigation and referencing
* HomepageComponent- path:''
* BioLayoutComponent- path:'whatsAsheetz'
* ScripLayoutComponent- path:'scrip'
* SearchLayoutComponent- path:'search'
* KidsLayoutComponent- path:'kids'
* CharitiesComponent- path:'charities'
4. Added functionality to the following buttons located in app-side-nav by including a pathway from each 
* 'Find a Sheetz' leads to /search
* The buttons enclosed in 'Whats a Sheetz?' lead to /whatsAsheetz
* Charities leads to /charities
* Scip Program leads to /scrip
* SheetsforTheKidz leads to /kids
5.Added router-outlet to app.component.html 
# Bonus Features
1. Moved all features within app.component.html into homepage.component.html except for app-side-nav and app-footer
2.Updated app-side-nav to allow for the enclosed dropdowns with the main dropdown button to function properly
 

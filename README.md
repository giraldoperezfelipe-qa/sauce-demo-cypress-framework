# Sauce demo cypress js framework

This is a small, end-to-end automation testing demo built using JS and Cypress, targeting the demo e-commerce store SauceDemo.

Note: A falling scenario exists in purpose. This scenario is indeed a bug!

https://github.com/user-attachments/assets/b5c6adc1-6fc3-4d5a-b5fd-576deeb3440a

## 🚀 Features

1. Automated Login Flow: Tests standard users, locked-out users, and performance glitch users.
2. Shopping Cart Operations: Adds items to the cart, verifies item details, and removes items.
3. Checkout Process: Fills out checkout information and completes a successful order.

## 🛠️ Prerequisites

Make sure you have the following installed on your machine:
-   Node JS (current project version 24.22.0)
-   Java (current project version 25.0.5)

## 📦 Installation & Setup

1. Add the variables 'CYPRESS_SAUCE_USER' and 'CYPRESS_SAUCE_PASS' with the corresponding values shown in the home page of sauce demo to your environment (Linux or Windows), before executing the repo. 

2. Clone the repository:
```bash
git clone <REPO_LINK>
cd sauce-demo-cypress-framework
```

## 🏃‍♂️ Running the Tests

1. To run the demo script or test suite, use the following command (headless):
```bash
npx cypress run
```
<img width="1917" height="962" alt="Screenshot 2026-12-21 220257" src="https://github.com/user-attachments/assets/08c762aa-98b5-49dd-b37c-fa499b874a53" />

2. If you want to see the execution live, use:
```bash    
npx cypress open
```

## 📊 Allure Reporting
**Generate and open the Cypress mochawesome report**

This report includes screenshots on failure!
You can find the report in the path _\cypress\reports\html_

<img width="1916" height="872" alt="image" src="https://github.com/user-attachments/assets/80cb1bc6-c1f8-4f2f-88db-a2e22399332f" />
<img width="1913" height="875" alt="image" src="https://github.com/user-attachments/assets/7abd8894-cb2c-4232-87d8-29dc4d5eebc2" />

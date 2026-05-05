# Scenarios

## Scenario 1

Scenario 1: It should be possible to add a product to the cart
Create test add-to-cart.spec.ts for
    Given I'm on the homepage
    When I open the product detail page of "Mug The best is yet to come"
    And I save the price of this product from the page
    And I add 1 product to the cart
    And I open the cart
    Then I should see I added the right product
    And I should see that I added the right quantity
    And the total should be right
close the browser

## Scenario 2

Scenario 2: It should be possible to send a contact request
Create a playwright test in the file send-contact-request.spec.ts for
    Given I'm on the homepage
    When I open the contact us page
    And I complete the form
    Then I should see that I sent a contact request
close the browser


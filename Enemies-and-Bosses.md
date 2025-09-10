enemies and bosses are the main way to make stages more challenging. 

# Enemies

Enemies are simpler than bosses, and generally don't need a complicated system to handle their AI. Enemies by default do not come with a state machine, but they do come with a function that is called during step. 

## ComponentDamageable

Enemies, alongside anything else that can take damage, come with ComponentDamageable. CD, as I will call it, contains values for health, max health, and handles collisions with projectiles or damage zones. 
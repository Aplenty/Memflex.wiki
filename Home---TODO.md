List of improvements needed

* Allow getting user by Id, not only username. This makes it so you don't need to send both username & group to lookup a user as for instance administrator.

* Delete user

* Hooks to allow code to be called to make it work better with Unit of Work pattern so that Memflex does not just do it's thing and then count on the rest to work. Currently you might be able to create a user but then something else might fail that should have been in same Unit of Work.
Have the image move in the direction of the mouse when the mouse is clicked.
Halt the image when it arrives at the clicked point.

function create() {
    game.physics.startSystem(Phaser.Physics.ARCADE);
    sprite = game.add.sprite(game.world.centerX, game.world.centerY, 'phaser');
    sprite.anchor.set(0.5);
    game.physics.arcade.enable(sprite);

    game.input.onDown.add(listener);
}

function listener() {
        x = game.input.activePointer.clientX;
        y = game.input.activePointer.clientY;
}

function update () {
    //  If the sprite is > 8px away from the pointer then let's move to it
    if (game.physics.arcade.distanceToXY(sprite, x, y) > 8)
    {   
        game.physics.arcade.moveToXY(sprite, x, y, 300);
    }   
    else
    {
        sprite.body.velocity.set(0);
    }  
}

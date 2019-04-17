# Basic functions

### nis.Create( type[string], parent[panel] )
> type[string] has to be the name of an existing panel class

_Create, draw and returns a [**panel**](https://github.com/Nogitsu/NIS/wiki/Panel)_


### nis.PopUp( title[string], message[string], type[string] )
> type[string] has to be "error" or "info"
_returns a popup frame which will be shown in the center of the screen_


### nis.draw()
_Needs to be placed in love.draw()_


### nis.update( dt )
_Needs to be placed in love.update()_


### nis.resize( w, h )
_Needs to be placed in love.resize()_


### nis.mousereleased( x, y, button )
_Needs to be placed in love.mousereleased()_


### nis.mousepressed( x, y, button )
_Needs to be placed in love.mousepressed()_


### nis.mousemoved( x, y, dx, dy )
_Needs to be placed in love.mousemoved()_
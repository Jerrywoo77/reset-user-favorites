# reset-user-favorites
function resetUserFavorites() external override {
        delete userFavorites[msg.sender];
       }

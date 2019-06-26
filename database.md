# User
``` javascript
const User = sequelize.define('user', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    username: { type: Sequelize.STRING },
    password: { type: Sequelize.STRING }
});
```

# Genre
``` javascript
const Genre = sequelize.define('genre', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    name: { type: Sequelize.STRING }
});
```

# Group
``` javascript
const Group = sequelize.define('group', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    group_name: { type: Sequelize.TEXT },
    privacy: { type: Sequelize.INTEGER }
});
```

# Video
``` javascript
const Video = sequelize.define('video', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    title: { type: Sequelize.STRING },
    path: { type: Sequelize.STRING },
    stream: { type: Sequelize.STRING },
    icon: { type: Sequelize.STRING },
    description: { type: Sequelize.STRING },
    size: { type: Sequelize.BIGINT },
    count: { type: Sequelize.BIGINT },
    type: { type: Sequelize.STRING },
    genre_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Genre,
            key: 'id'
        }
    },
    group_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Group,
            key: 'id'
        }
    },
    timestamp: { type: Sequelize.DATE, defaultValue: Sequelize.NOW }
});
```

# History
``` javascript
const BrowseHistory = sequelize.define('history', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    video_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Video,
            key: 'id'
        }
    },
});
```

# Comment
``` javascript
const Comment = sequelize.define('comment', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    video_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Video,
            key: 'id'
        }
    },
    text: { type: Sequelize.TEXT },
    timestamp: { type: Sequelize.DATE, defaultValue: Sequelize.NOW }
});
```

# Rating
``` javascript
const Rating = sequelize.define('rating', {
    id: { type: Sequelize.INTEGER, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    video_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Video,
            key: 'id'
        }
    },
    rating: { type: Sequelize.INTEGER }
});
```

# Group User
``` javascript
const GroupUser = sequelize.define('groupuser', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    group_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Group,
            key: 'id'
        }
    }
});
```

# Group Invites
``` javascript
const GroupInvites = sequelize.define('groupinvites', {
    id: { type: Sequelize.BIGINT, autoIncrement: true, primaryKey: true },
    user_id: {
        type: Sequelize.BIGINT,
        references: {
            model: User,
            key: 'id'
        }
    },
    group_id: {
        type: Sequelize.BIGINT,
        references: {
            model: Group,
            key: 'id'
        }
    }

});
```
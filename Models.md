####Game Model

Represents games for different module types (Apple Market, Entry&Exit) where player can join or create new ones.

    id: {
      primaryKey: true,
      type: 'integer',
      autoIncrement: true
    },

    name: {
      type: 'string',
      required: true
    },

    playerMax: {
      type: 'integer',
      required: false,
      defaultsTo: 20
    },

    sessionMax: {
      type: 'integer',
      required: false,
      defaultsTo: 3
    },

    module:{
      model: 'module',
      required: true
    },

    user: {
      collection: 'user',
      type: 'array'
    },

    started: {
      type: 'boolean',
      defaultsTo: false
    },

    finished: {
      type: 'boolean',
      defaultsTo: false
    },

    deleted: {
      type: 'boolean',
      defaultsTo: false
    },

    toJSON: function() {
      var obj = this.toObject();
      delete obj.deleted;
      return obj;
    }
const Discord = require("discord.js");

exports.run = async (client, message, args) => {
    let embed = new Discord.MessageEmbed()
    .setTitle(`Central de comandos`)
    .setDescription(`**__Clique no emoji abaixo para tal lugar destinado:__**

    <:1_:806527668723384320> **Moderação** 
    <:11:806527667943112744> **Games**     
    <:12:806527668744093696> **Informações**
    <:13:806527668635697212> **Utilidades**
    
    `)
    .setColor("#6362b0")
    .setImage("https://cdn.discordapp.com/attachments/805832198472728636/806270427516895242/Jogos_e_afins_1.png")
    .setThumbnail("https://media.discordapp.net/attachments/805832198472728636/806292481019871262/gf.png")
    
    message.channel.send(embed).then(msg => {
      msg.react("<:1_:806527668723384320>")
      msg.react("<:11:806527667943112744>")
      msg.react("<:12:806527668744093696>")
      msg.react("<:13:806527668635697212>")

      let filtro1 = (r, u) => r.emoji.name === '806527668723384320' && u.id === message.author.id;
      let filtro2 = (r, u) => r.emoji.name === '<:11:806527667943112744>' && u.id === message.author.id;
      let filtro3 = (r, u) => r.emoji.name === '<:12:806527668744093696>' && u.id === message.author.id;
      let filtro4 = (r, u) => r.emoji.name === '<:13:806527668635697212>' && u.id === message.author.id;

      let coletor = msg.createReactionCollector(filtro1);
      let coletor2 = msg.createReactionCollector(filtro2);
      let coletor3 = msg.createReactionCollector(filtro3);
      let coletor4 = msg.createReactionCollector(filtro4);

      coletor.on("collect", c => {
        let embed = new Discord.MessageEmbed()
        .setTitle(`Comandos De Moderação`)
        .setDescription(`
        **a!ticket**
        **a!ping**
        **a!clear**
        
        `)
        .setColor("#6362b0")
        .setImage("https://cdn.discordapp.com/attachments/805832198472728636/806273787434762311/mod.png")
        .setThumbnail("https://cdn.discordapp.com/attachments/805832198472728636/806305309399449610/Design_sem_nomefg-removebg-preview.png")
        
        msg.edit(embed)
      })

      coletor2.on("collect", c => {
        let embed = new Discord.MessageEmbed()
        .setTitle(`Comandos De Diversão`)
        .setDescription(`
        **a!forca**
        **a!8ball**
        **a!jokempo*
        **a!say**
        
        `)
        .setColor("#6362b0")
        .setImage("https://cdn.discordapp.com/attachments/805832198472728636/806271932671459369/ddddd.png")
        .setThumbnail("https://media.discordapp.net/attachments/805832198472728636/806303840902316042/My_Post__3_bbbb-removebg-preview.png?width=479&height=492")

        msg.edit(embed)
      })

      coletor3.on("collect", c => {
        let embed = new Discord.MessageEmbed()
        .setTitle(`Comandos De Informação`)
        .setDescription(`
        **a!avatar**
        **a!userinfo**
        
        `)
        .setColor("#6362b0")
        .setImage("https://cdn.discordapp.com/attachments/805832198472728636/806273326275493951/lsaalalala.png")
        .setThumbnail("https://cdn.discordapp.com/attachments/805832197441323008/806308371841679411/Design_sem_nome-removebg-preview.png")
        
        msg.edit(embed)
      })

      coletor4.on("collect", c => {
        let embed = new Discord.MessageEmbed()
        .setTitle(`Comandos De Utilidades`)
        .setDescription(`
        **!ticket**
        **a!ping**
        **a!clear**
        **a!afk**
        
        `)
        .setColor("#6362b0")
        .setImage("https://cdn.discordapp.com/attachments/805832198472728636/806272513356857344/Jogos_e_afinsdfddf.png")
        .setThumbnail("https://cdn.discordapp.com/attachments/805832198472728636/806310688581746718/Design_sem_nome-removebg-preview.png")
        
        msg.edit(embed)
      })
    })
 }
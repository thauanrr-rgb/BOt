const { Client, GatewayIntentBits, EmbedBuilder } = require('discord.js');
const API = require('call-of-duty-api')();

// Configurações
const config = {
    token: 'TOKEN_DO_SEU_BOT_DISCORD',
    ssoToken: 'SEU_SSO_TOKEN_DA_ACTIVISION', // Obtido via inspeção de cookie no site da Activision
    channelId: 'ID_DO_CANAL',
    updateInterval: 60000 * 5, // 5 minutos (evita ser bloqueado pela API)
    players: [
        { name: 'Player1#1234', platform: 'battle' }, // 'battle', 'psn', 'xbl', 'acti'
        { name: 'Player2#5678', platform: 'acti' }
    ]
};

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

async function getWarzoneStats() {
    try {
        await API.login(config.ssoToken);
        
        let leaderboard = [];

        for (const p of config.players) {
            // Busca dados do Warzone (WZ)
            const data = await API.MWstats(p.name, p.platform);
            const stats = data.lifetime.mode['br'].properties; // 'br' para Battle Royale

            leaderboard.push({
                name: p.name.split('#')[0],
                kills: stats.kills,
                deaths: stats.deaths,
                kd: stats.kdRatio.toFixed(2),
                wins: stats.wins
            });
        }

        // Ordena por Kills (do maior para o menor)
        return leaderboard.sort((a, b) => b.kills - a.kills);
    } catch (err) {
        console.error("Erro na API da Activision:", err);
        return null;
    }
}

client.once('ready', () => {
    console.log(`Monitor de Warzone ativo como ${client.user.tag}`);
    updateLeaderboard();
});

async function updateLeaderboard() {
    const channel = await client.channels.fetch(config.channelId);
    const stats = await getWarzoneStats();

    if (stats && channel) {
        const embed = new EmbedBuilder()
            .setTitle('🏆 Ranking Warzone - Inimigos da Win')
            .setColor('#2ecc71')
            .setThumbnail('https://i.imgur.com/example_cod_logo.png')
            .setTimestamp();

        let tableHeader = "```\nPos | Jogador        | Kills  | Mortes | K/D\n";
        tableHeader += "--------------------------------------------\n";

        stats.forEach((p, index) => {
            const pos = (index + 1).toString().padStart(2, ' ');
            const name = p.name.padEnd(14, ' ');
            const k = p.kills.toString().padStart(6, ' ');
            const d = p.deaths.toString().padStart(6, ' ');
            const kd = p.kd.toString().padStart(4, ' ');
            
            tableHeader += `${pos}  | ${name} | ${k} | ${d} | ${kd}\n`;
        });

        tableHeader += "```";
        embed.setDescription(tableHeader);

        // Lógica de edição de mensagem para evitar spam
        const messages = await channel.messages.fetch({ limit: 5 });
        const lastBotMsg = messages.find(m => m.author.id === client.user.id);

        if (lastBotMsg) {
            await lastBotMsg.edit({ embeds: [embed] });
        } else {
            await channel.send({ embeds: [embed] });
        }
    }

    setTimeout(updateLeaderboard, config.updateInterval);
}

client.login(config.token);

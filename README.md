import React, { useMemo, useState } from "react";

const createRound1Groups = () =>
  Array.from({ length: 20 }, (_, groupIndex) => ({
    id: `R1-G${groupIndex + 1}`,
    title: `Round 1 - Group ${groupIndex + 1}`,
    players: Array.from({ length: 4 }, (_, playerIndex) => ({
      id: `P${groupIndex * 4 + playerIndex + 1}`,
      name: `Player ${groupIndex * 4 + playerIndex + 1}`,
      advanced: false,
    })),
  }));

const createEmptyGroupWinners = (groupCount) => Array.from({ length: groupCount }, () => []);

const chunkPlayers = (players, size, count, titlePrefix) =>
  Array.from({ length: count }, (_, index) => ({
    id: `${titlePrefix}-${index + 1}`,
    title: `${titlePrefix} ${index + 1}`,
    players: players.slice(index * size, index * size + size),
  }));

const defaultPrizeBreakdown = [
  { id: "champion", label: "Champion", percentage: 30 },
  { id: "second", label: "2nd Place", percentage: 20 },
  { id: "third", label: "3rd Place", percentage: 15 },
  { id: "fourthToThirteenth", label: "4th–13th Place", percentage: 25 },
  { id: "participation", label: "Participation / Raffle", percentage: 10 },
];

const formatAmount = (value) => {
  const numberValue = Number(value);
  if (!Number.isFinite(numberValue)) return "0";
  return new Intl.NumberFormat("en-US", { maximumFractionDigits: 2 }).format(numberValue);
};

const runSelfTests = () => {
  const round1 = createRound1Groups();
  const fortyPlayers = Array.from({ length: 40 }, (_, index) => `Player ${index + 1}`);
  const twentyPlayers = Array.from({ length: 20 }, (_, index) => `Player ${index + 1}`);
  const sixteenPlayers = Array.from({ length: 16 }, (_, index) => `Player ${index + 1}`);
  const twelvePlayers = Array.from({ length: 12 }, (_, index) => `Player ${index + 1}`);

  const round2Groups = chunkPlayers(fortyPlayers, 4, 10, "Round 2 - Group");
  const quarterFinalGroups = chunkPlayers(twentyPlayers, 5, 4, "Quarter-Finals - Match");
  const semiFinalGroups = chunkPlayers(sixteenPlayers, 4, 4, "Semi-Finals - Match");
  const finalGroups = chunkPlayers(twelvePlayers, 4, 3, "Finals - Match");
  const prizeTotal = defaultPrizeBreakdown.reduce((sum, prize) => sum + prize.percentage, 0);

  return [
    { name: "Round 1 creates 20 groups", passed: round1.length === 20 },
    { name: "Round 1 creates 80 players", passed: round1.flatMap((group) => group.players).length === 80 },
    { name: "Round 2 structure is 10 matches of 4", passed: round2Groups.length === 10 && round2Groups.every((group) => group.players.length === 4) },
    { name: "Quarter-Finals structure is 4 matches of 5", passed: quarterFinalGroups.length === 4 && quarterFinalGroups.every((group) => group.players.length === 5) },
    { name: "Semi-Finals structure is 4 matches of 4", passed: semiFinalGroups.length === 4 && semiFinalGroups.every((group) => group.players.length === 4) },
    { name: "Finals structure is 3 matches of 4", passed: finalGroups.length === 3 && finalGroups.every((group) => group.players.length === 4) },
    { name: "Default prize percentages equal 100%", passed: prizeTotal === 100 },
  ];
};

export default function EditableTournamentBracket() {
  const [round1, setRound1] = useState(() => createRound1Groups());
  const [round2WinnersByGroup, setRound2WinnersByGroup] = useState(() => createEmptyGroupWinners(10));
  const [quarterFinalWinnersByGroup, setQuarterFinalWinnersByGroup] = useState(() => createEmptyGroupWinners(4));
  const [semiFinalWinnersByGroup, setSemiFinalWinnersByGroup] = useState(() => createEmptyGroupWinners(4));
  const [thirteenthPlace, setThirteenthPlace] = useState("");
  const [finalWinnersByGroup, setFinalWinnersByGroup] = useState(() => createEmptyGroupWinners(3));
  const [championshipRankings, setChampionshipRankings] = useState(["", "", ""]);
  const [fourthToTwelfthRankings, setFourthToTwelfthRankings] = useState(Array(9).fill(""));
  const [draggedPlayer, setDraggedPlayer] = useState(null);
  const [totalPrizePool, setTotalPrizePool] = useState("100000");
  const [prizeBreakdown, setPrizeBreakdown] = useState(defaultPrizeBreakdown);
  const [showTests, setShowTests] = useState(false);

  const testResults = useMemo(() => runSelfTests(), []);

  const round1Advanced = useMemo(
    () => round1.flatMap((group) => group.players.filter((player) => player.advanced).map((player) => player.name)),
    [round1]
  );

  const round2Winners = useMemo(() => round2WinnersByGroup.flat(), [round2WinnersByGroup]);
  const quarterFinalWinners = useMemo(() => quarterFinalWinnersByGroup.flat(), [quarterFinalWinnersByGroup]);
  const semiFinalWinners = useMemo(() => semiFinalWinnersByGroup.flat(), [semiFinalWinnersByGroup]);
  const finalWinners = useMemo(() => finalWinnersByGroup.flat(), [finalWinnersByGroup]);

  const round2Groups = useMemo(() => chunkPlayers(round1Advanced, 4, 10, "Round 2 - Group"), [round1Advanced]);
  const quarterFinalGroups = useMemo(() => chunkPlayers(round2Winners, 5, 4, "Quarter-Finals - Match"), [round2Winners]);
  const semiFinalGroups = useMemo(() => chunkPlayers(quarterFinalWinners, 4, 4, "Semi-Finals - Match"), [quarterFinalWinners]);
  const finalGroups = useMemo(() => chunkPlayers(semiFinalWinners, 4, 3, "Finals - Match"), [semiFinalWinners]);

  const quarterFinalLosers = useMemo(() => {
    return quarterFinalGroups.flatMap((group, groupIndex) =>
      group.players.filter((player) => !quarterFinalWinnersByGroup[groupIndex].includes(player))
    );
  }, [quarterFinalGroups, quarterFinalWinnersByGroup]);

  const finalLosers = useMemo(() => {
    return finalGroups.flatMap((group, groupIndex) =>
      group.players.filter((player) => !finalWinnersByGroup[groupIndex].includes(player))
    );
  }, [finalGroups, finalWinnersByGroup]);

  const totalPrizePoolNumber = Number(totalPrizePool) || 0;
  const totalPercentage = prizeBreakdown.reduce((sum, prize) => sum + (Number(prize.percentage) || 0), 0);

  const updatePlayerName = (groupIndex, playerIndex, value) => {
    setRound1((prev) =>
      prev.map((group, currentGroupIndex) =>
        currentGroupIndex !== groupIndex
          ? group
          : {
              ...group,
              players: group.players.map((player, currentPlayerIndex) =>
                currentPlayerIndex !== playerIndex ? player : { ...player, name: value }
              ),
            }
      )
    );
  };

  const toggleRound1Winner = (groupIndex, playerIndex) => {
    setRound1((prev) =>
      prev.map((group, currentGroupIndex) => {
        if (currentGroupIndex !== groupIndex) return group;
        const selectedCount = group.players.filter((player) => player.advanced).length;
        const targetPlayer = group.players[playerIndex];
        if (!targetPlayer.advanced && selectedCount >= 2) return group;
        return {
          ...group,
          players: group.players.map((player, currentPlayerIndex) =>
            currentPlayerIndex !== playerIndex ? player : { ...player, advanced: !player.advanced }
          ),
        };
      })
    );
  };

  const toggleGroupWinner = (setWinnerGroups, groupIndex, playerName, maxWinnersPerGroup) => {
    if (!playerName) return;
    setWinnerGroups((prev) =>
      prev.map((groupWinners, currentGroupIndex) => {
        if (currentGroupIndex !== groupIndex) return groupWinners;
        if (groupWinners.includes(playerName)) return groupWinners.filter((winner) => winner !== playerName);
        if (groupWinners.length >= maxWinnersPerGroup) return groupWinners;
        return [...groupWinners, playerName];
      })
    );
  };

  const updatePrizePercentage = (id, value) => {
    setPrizeBreakdown((prev) =>
      prev.map((prize) =>
        prize.id === id ? { ...prize, percentage: value === "" ? "" : Number(value) } : prize
      )
    );
  };

  const assignChampionshipRank = (index, playerName) => {
    if (!playerName) return;
    setChampionshipRankings((prev) => {
      const updated = prev.map((player) => (player === playerName ? "" : player));
      updated[index] = playerName;
      return updated;
    });
  };

  const handleChampionshipDrop = (index) => {
    assignChampionshipRank(index, draggedPlayer);
    setDraggedPlayer(null);
  };

  const resetBracket = () => {
    setRound1(createRound1Groups());
    setRound2WinnersByGroup(createEmptyGroupWinners(10));
    setQuarterFinalWinnersByGroup(createEmptyGroupWinners(4));
    setSemiFinalWinnersByGroup(createEmptyGroupWinners(4));
    setThirteenthPlace("");
    setFinalWinnersByGroup(createEmptyGroupWinners(3));
    setChampionshipRankings(["", "", ""]);
    setFourthToTwelfthRankings(Array(9).fill(""));
    setDraggedPlayer(null);
    setTotalPrizePool("100000");
    setPrizeBreakdown(defaultPrizeBreakdown);
    setShowTests(false);
  };

  const GroupCard = ({ title, children }) => (
    <div className="rounded-2xl border bg-white p-4 shadow-sm">
      <div className="mb-3 flex items-center gap-2 text-sm font-semibold">
        <span>👥</span>
        <span>{title}</span>
      </div>
      <div className="space-y-2">{children}</div>
    </div>
  );

  const PlayerButton = ({ player, selected, onClick }) => (
    <button
      onClick={onClick}
      disabled={!player}
      className={`flex min-h-10 w-full items-center justify-between rounded-xl border px-3 py-2 text-sm transition ${
        selected ? "border-slate-900 bg-slate-900 text-white" : "border-slate-200 bg-white text-slate-900 hover:bg-slate-100"
      } ${!player ? "cursor-not-allowed opacity-50" : ""}`}
    >
      <span className="truncate">{player || "Waiting for player"}</span>
      <span className="ml-2 text-xs">{selected ? "Winner" : "Pick"}</span>
    </button>
  );

  const RoundSection = ({ title, subtitle, children }) => (
    <section className="space-y-4">
      <div className="sticky top-0 z-10 bg-slate-50 py-2">
        <h2 className="text-xl font-bold">{title}</h2>
        <p className="text-sm text-slate-600">{subtitle}</p>
      </div>
      <div className="space-y-4">{children}</div>
    </section>
  );

  return (
    <div className="min-h-screen bg-slate-50 p-6 text-slate-900">
      <div className="mx-auto max-w-[3000px] space-y-6">
        <div className="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
          <div>
            <h1 className="flex items-center gap-2 text-3xl font-bold">
              <span>🏆</span>
              <span>80-Player Tournament Bracket</span>
            </h1>
            <p className="mt-1 text-slate-600">
              Format: 80 → 40 → 20 → Quarter-Finals 16 → Semi-Finals 12 + 13th Place → Finals 3 → Championship
            </p>
          </div>
          <div className="flex flex-wrap gap-2">
            <button onClick={() => setShowTests((value) => !value)} className="rounded-xl border bg-white px-4 py-2 text-sm font-semibold hover:bg-slate-100">
              {showTests ? "Hide Tests" : "Show Tests"}
            </button>
            <button onClick={resetBracket} className="rounded-xl border bg-white px-4 py-2 text-sm font-semibold hover:bg-slate-100">
              ↻ Reset Bracket
            </button>
          </div>
        </div>

        {showTests && (
          <div className="rounded-2xl border bg-white p-4 shadow-sm">
            <h2 className="mb-3 text-lg font-bold">Self-Test Results</h2>
            <div className="grid grid-cols-1 gap-2 md:grid-cols-2 xl:grid-cols-3">
              {testResults.map((test) => (
                <div
                  key={test.name}
                  className={`rounded-xl border px-3 py-2 text-sm ${test.passed ? "border-green-100 bg-green-50" : "border-red-100 bg-red-50"}`}
                >
                  <span className="font-semibold">{test.passed ? "Passed" : "Failed"}</span>: {test.name}
                </div>
              ))}
            </div>
          </div>
        )}

        <div className="grid grid-cols-1 gap-5 xl:grid-cols-7">
          <RoundSection title="Round 1" subtitle="20 groups, 4 players each. Select Top 2 per group.">
            {round1.map((group, groupIndex) => (
              <GroupCard key={group.id} title={group.title}>
                {group.players.map((player, playerIndex) => (
                  <div key={player.id} className="flex gap-2">
                    <input
                      value={player.name}
                      onChange={(event) => updatePlayerName(groupIndex, playerIndex, event.target.value)}
                      className="min-w-0 flex-1 rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm"
                    />
                    <button
                      onClick={() => toggleRound1Winner(groupIndex, playerIndex)}
                      className={`min-w-[78px] rounded-xl border px-3 py-2 text-sm font-semibold ${
                        player.advanced ? "border-slate-900 bg-slate-900 text-white" : "border-slate-200 bg-white hover:bg-slate-100"
                      }`}
                    >
                      {player.advanced ? "Winner" : "Pick"}
                    </button>
                  </div>
                ))}
              </GroupCard>
            ))}
          </RoundSection>

          <RoundSection title="Round 2" subtitle="10 groups, 4 players each. Select Top 2 per group.">
            {round2Groups.map((group, groupIndex) => (
              <GroupCard key={group.id} title={group.title}>
                {group.players.length ? (
                  group.players.map((player) => (
                    <PlayerButton
                      key={`${group.id}-${player}`}
                      player={player}
                      selected={round2WinnersByGroup[groupIndex].includes(player)}
                      onClick={() => toggleGroupWinner(setRound2WinnersByGroup, groupIndex, player, 2)}
                    />
                  ))
                ) : (
                  <div className="text-sm text-slate-400">Pick Round 1 winners first</div>
                )}
              </GroupCard>
            ))}
          </RoundSection>

          <RoundSection title="Quarter-Finals" subtitle="20 players. 4 matches, 5 players each. Select Top 4 per match. Total: 16 semi-finalists.">
            {quarterFinalGroups.map((group, groupIndex) => (
              <GroupCard key={group.id} title={`${group.title} — Top 4`}>
                {group.players.length ? (
                  group.players.map((player) => (
                    <PlayerButton
                      key={`${group.id}-${player}`}
                      player={player}
                      selected={quarterFinalWinnersByGroup[groupIndex].includes(player)}
                      onClick={() => toggleGroupWinner(setQuarterFinalWinnersByGroup, groupIndex, player, 4)}
                    />
                  ))
                ) : (
                  <div className="text-sm text-slate-400">Pick Round 2 winners first</div>
                )}
              </GroupCard>
            ))}
          </RoundSection>

          <RoundSection title="Semi-Finals" subtitle="16 players. 4 matches, 4 players each. Select Top 3 per match.">
            {semiFinalGroups.map((group, groupIndex) => (
              <GroupCard key={group.id} title={`${group.title} — Top 3`}>
                {group.players.length ? (
                  group.players.map((player) => (
                    <PlayerButton
                      key={`${group.id}-${player}`}
                      player={player}
                      selected={semiFinalWinnersByGroup[groupIndex].includes(player)}
                      onClick={() => toggleGroupWinner(setSemiFinalWinnersByGroup, groupIndex, player, 3)}
                    />
                  ))
                ) : (
                  <div className="text-sm text-slate-400">Pick Quarter-Finals winners first</div>
                )}
              </GroupCard>
            ))}

            <GroupCard title="13th Place Match">
              <div className="text-xs text-slate-500">Losers from Quarter-Finals. Pick who places 13th.</div>
              {quarterFinalLosers.length ? (
                quarterFinalLosers.map((player) => (
                  <PlayerButton
                    key={`13th-${player}`}
                    player={player}
                    selected={thirteenthPlace === player}
                    onClick={() => setThirteenthPlace((current) => (current === player ? "" : player))}
                  />
                ))
              ) : (
                <div className="text-sm text-slate-400">Quarter-Final losers will appear here</div>
              )}
            </GroupCard>
          </RoundSection>

          <RoundSection title="Finals" subtitle="12 players. 3 matches, 4 players each. Select 1 winner per match for Championship.">
            {finalGroups.map((group, groupIndex) => (
              <GroupCard key={group.id} title={`${group.title} — Top 1`}>
                {group.players.length ? (
                  group.players.map((player) => (
                    <PlayerButton
                      key={`${group.id}-${player}`}
                      player={player}
                      selected={finalWinnersByGroup[groupIndex].includes(player)}
                      onClick={() => toggleGroupWinner(setFinalWinnersByGroup, groupIndex, player, 1)}
                    />
                  ))
                ) : (
                  <div className="text-sm text-slate-400">Pick Semi-Finals winners first</div>
                )}
              </GroupCard>
            ))}

            <GroupCard title="4th–12th Place">
              <div className="text-xs text-slate-500">Automatically ranked based on elimination (Finals losers).</div>
              {finalLosers.length ? (
                finalLosers.map((player, index) => (
                  <div key={player} className="flex items-center gap-2 rounded-xl border px-3 py-2 text-sm bg-slate-50">
                    <span className="w-12 font-semibold">#{index + 4}</span>
                    <span>{player}</span>
                  </div>
                ))
              ) : (
                <div className="text-sm text-slate-400">Finals losers will appear here</div>
              )}
            </GroupCard>
          </RoundSection>

          <RoundSection title="Championship" subtitle="3 players. First eliminated = 3rd, second eliminated = 2nd, last remaining = Champion.">
            <GroupCard title={`Championship Players (${finalWinners.length}/3)`}>
              {finalWinners.length ? (
                finalWinners.map((player, index) => (
                  <div
                    key={`${player}-${index}`}
                    draggable
                    onDragStart={() => setDraggedPlayer(player)}
                    className="cursor-move rounded-xl border border-amber-100 bg-amber-50 px-3 py-2 text-sm hover:bg-amber-100"
                  >
                    {player}
                  </div>
                ))
              ) : (
                <div className="text-sm text-slate-400">Pick Finals winners first</div>
              )}
            </GroupCard>

            <GroupCard title="Top 3 Winners">
              {["Champion", "2nd Place", "3rd Place"].map((label, index) => (
                <div
                  key={label}
                  onDragOver={(event) => event.preventDefault()}
                  onDrop={() => handleChampionshipDrop(index)}
                  className="rounded-xl border-2 border-dashed border-slate-300 bg-white p-3"
                >
                  <div className="mb-1 text-xs font-semibold text-slate-500">{label}</div>
                  <input
                    placeholder="Drag championship player here or type name"
                    value={championshipRankings[index]}
                    onChange={(event) => assignChampionshipRank(index, event.target.value)}
                    className="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm"
                  />
                </div>
              ))}
            </GroupCard>

            <GroupCard title="13th Place">
              <input
                value={thirteenthPlace}
                onChange={(event) => setThirteenthPlace(event.target.value)}
                placeholder="Pick from 13th Place Match"
                className="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm"
              />
            </GroupCard>
          </RoundSection>

          <RoundSection title="Prize Pool" subtitle="Edit total prize pool and percentages. Amounts auto-calculate.">
            <GroupCard title="Editable Prize Pool Breakdown">
              <div className="space-y-3 text-sm">
                <div className="space-y-1">
                  <div className="text-xs font-semibold text-slate-500">Total Prize Pool</div>
                  <input
                    type="number"
                    min="0"
                    value={totalPrizePool}
                    onChange={(event) => setTotalPrizePool(event.target.value)}
                    className="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm"
                  />
                </div>

                <div className="flex justify-between rounded-xl bg-slate-100 px-3 py-2">
                  <span>Total Percentage</span>
                  <b className={totalPercentage === 100 ? "text-green-700" : "text-red-700"}>{totalPercentage}%</b>
                </div>

                {prizeBreakdown.map((prize) => {
                  const percentage = Number(prize.percentage) || 0;
                  const amount = (totalPrizePoolNumber * percentage) / 100;

                  return (
                    <div key={prize.id} className="space-y-2 rounded-xl border bg-white p-3">
                      <div className="font-semibold">{prize.label}</div>
                      <div className="grid grid-cols-2 gap-2">
                        <div>
                          <div className="mb-1 text-xs text-slate-500">Percentage</div>
                          <input
                            type="number"
                            min="0"
                            value={prize.percentage}
                            onChange={(event) => updatePrizePercentage(prize.id, event.target.value)}
                            className="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm"
                          />
                        </div>
                        <div>
                          <div className="mb-1 text-xs text-slate-500">Amount</div>
                          <div className="min-h-10 rounded-xl bg-slate-100 px-3 py-2 text-right font-bold">
                            {formatAmount(amount)}
                          </div>
                        </div>
                      </div>
                    </div>
                  );
                })}
              </div>
            </GroupCard>
          </RoundSection>
        </div>
      </div>
    </div>
  );
}

# Stubborn Functions Inventory

Historical BW1W120 snapshot at `0384211f8daeacabf26089a99a0b151ab9553787`. The 468 rows are organized by the initial classifier. A displayed 100% can still have a relocation difference. These labels describe the comparison and do not classify verified root causes or current matching status.

[Read the completed audit and its evidence limits](https://github.com/boltz/bw1-decomp/wiki/Stubborn-Functions-Study).

## Symbol naming or relocation only (57)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 100.00% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::DisplayStatistics(void)</code> | 3224 |
| 100.00% | <code>runblack/Black/Game</code> | <code>public: virtual int __thiscall GGame::Save(class GameOSFile &amp;)</code> | 1943 |
| 100.00% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::GenerateHTML(void)</code> | 1570 |
| 100.00% | <code>runblack/Black/GJProperty</code> | <code>class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __cdecl std::operator&gt;&gt;(class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp;, class std::basic_string&lt;char, struct std::char_traits&lt;char&gt;, class std::allocator&lt;char&gt; &gt; &amp;)</code> | 810 |
| 100.00% | <code>runblack/Black/GJProperty</code> | <code>class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __cdecl std::operator&lt;&lt;(class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp;, char)</code> | 719 |
| 100.00% | <code>runblack/Black/GJProperty</code> | <code>class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __cdecl std::operator&lt;&lt;(class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp;, char const *)</code> | 679 |
| 100.00% | <code>runblack/Black/GJProperty</code> | <code>public: bool __thiscall std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt;::ipfx(bool)</code> | 698 |
| 100.00% | <code>runblack/Black/CreatureSelect</code> | <code>public: virtual void __thiscall CreatureSelect::Display(void)</code> | 627 |
| 100.00% | <code>runblack/Black/GJProperty</code> | <code>class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __cdecl std::operator&gt;&gt;(class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp;, char *)</code> | 583 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&lt;&lt;(float)</code> | 557 |
| 99.99% | <code>runblack/Black/GJPersistent</code> | <code>public: class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&lt;&lt;(void const *)</code> | 551 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&lt;&lt;(bool)</code> | 551 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&lt;&lt;(long)</code> | 551 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_ostream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&lt;&lt;(unsigned long)</code> | 551 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&gt;&gt;(int &amp;)</code> | 558 |
| 99.99% | <code>runblack/Lionhead/LH3DLib/development/LH3DLandscape</code> | <code>public: static void __fastcall LH3DLandscape::BlendCountry128(unsigned short *, unsigned long, unsigned short *, unsigned long, unsigned short *, unsigned long, unsigned short *, unsigned long)</code> | 616 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&gt;&gt;(bool &amp;)</code> | 515 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&gt;&gt;(long &amp;)</code> | 515 |
| 99.99% | <code>runblack/Black/GJProperty</code> | <code>public: class std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt; &amp; __thiscall std::basic_istream&lt;char, struct std::char_traits&lt;char&gt; &gt;::operator&gt;&gt;(float &amp;)</code> | 515 |
| 99.99% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::LockInGameState(bool, unsigned short *)</code> | 325 |
| 99.99% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::LockInGameState(bool, unsigned short *)</code> | 362 |
| 99.99% | <code>runblack/Black/VillagerReaction</code> | <code>public: virtual void __thiscall Villager::SetupReactToNewBuilding(class GameThingWithPos *, class Reaction *)</code> | 280 |
| 99.99% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>long __stdcall GameWindowProc(struct HWND__*, unsigned int, unsigned int, long)</code> | 2424 |
| 99.99% | <code>runblack/Black/Creature</code> | <code>public: static void __cdecl Creature::SwapMinds(class Creature *, class Creature *)</code> | 1800 |
| 99.98% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::UpdateMotion(void)</code> | 2080 |
| 99.97% | <code>runblack/Black/LHInetWeather</code> | <code>public: enum LH_RETURN __thiscall LHInetWeather::QueryWeatherByLocation(class LHInetWeatherLocation &amp;)</code> | 580 |
| 99.97% | <code>runblack/Black/GatheringInterface</code> | <code>public: static void __cdecl GatheringBox::ReadFriendListFromRegistry(void)</code> | 638 |
| 99.97% | <code>runblack/Black/MagicVortex</code> | <code>public: void __thiscall LandscapeVortexOut::DoPostObjectCreateThings(class Object *, float)</code> | 566 |
| 99.97% | <code>runblack/Black/Footpath</code> | <code>public: static void __cdecl GFootpath::GenerateRoutesBetween(class GameThingWithPos *, class GameThingWithPos *)</code> | 551 |
| 99.97% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>unsigned char __cdecl GetCharIndex(char)</code> | 84 |
| 99.97% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::AddSpeechItem(unsigned short *, class LHPlayer *, unsigned long)</code> | 530 |
| 99.96% | <code>runblack/Black/GatheringInterface</code> | <code>public: void __thiscall GatheringBox::UpdatePlayList(void)</code> | 432 |
| 99.96% | <code>runblack/Black/GatheringInterface</code> | <code>public: static void __cdecl GatheringBox::WriteFriendListToRegistry(void)</code> | 394 |
| 99.96% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::StartSession(void)</code> | 750 |
| 99.96% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::StateAction(void)</code> | 3012 |
| 99.96% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::StartSendingCharacterFile(void)</code> | 326 |
| 99.95% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: int __thiscall LHScreen::GetAvailableVidMem(void)</code> | 64 |
| 99.95% | <code>runblack/Black/LHInetWeather</code> | <code>public: enum LH_RETURN __thiscall LHInetWeather::CheckInternetConnection(void)</code> | 310 |
| 99.95% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::SelectLobby(void)</code> | 602 |
| 99.95% | <code>runblack/Black/Footpath</code> | <code>public: static int __cdecl GFootpath::AttemptRerenderFootpathWithCreatureRP(class GFootpathNode *, class GFootpathNode *, struct MapCoords const *)</code> | 292 |
| 99.92% | <code>runblack/Lionhead/LH3DLib/development/LHMatrix</code> | <code>float __cdecl atan360(float, float)</code> | 190 |
| 99.92% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: int __thiscall LHScreen::LHFlip(int)</code> | 172 |
| 99.91% | <code>runblack/Black/CreatureSubActions</code> | <code>public: int __thiscall Creature::SubStatePerformCreateHandObjectExNihilo(void)</code> | 179 |
| 99.91% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: enum LH_RETURN __thiscall LHScriptX&lt;unsigned short&gt;::LoadFile(char *, long *)</code> | 199 |
| 99.86% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::Disconnect(void)</code> | 259 |
| 99.85% | <code>runblack/Lionhead/LHLib/ver5.0/LHSurface</code> | <code>public: static enum LH_RETURN __cdecl LHSurface::RestoreAll(int)</code> | 74 |
| 99.78% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: void __thiscall LHScreen::SetFullscreenMode(int)</code> | 81 |
| 99.57% | <code>runblack/Lionhead/LHLib/ver5.0/LHSurface</code> | <code>public: enum LH_RETURN __thiscall LHSurface::Clear(void)</code> | 60 |
| 99.50% | <code>runblack/Black/DanceKey</code> | <code>public: virtual char * __thiscall DanceKeyAction::GetDebugText(void)</code> | 6 |
| 99.50% | <code>runblack/Black/DanceKey</code> | <code>public: virtual char * __thiscall DanceKeyFrame::GetDebugText(void)</code> | 6 |
| 99.50% | <code>runblack/Black/FishFarm</code> | <code>public: virtual char * __thiscall FishFarm::GetDebugText(void)</code> | 6 |
| 99.44% | <code>runblack/Lionhead/LHLib/ver5.0/LHSurface</code> | <code>public: static void __cdecl LHSurface::InvalidateAll(void)</code> | 22 |
| 99.00% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>void __cdecl LHAssertBeforeForce(void)</code> | 15 |
| 99.00% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>void __cdecl LHAssertAfterForce(void)</code> | 15 |
| 98.75% | <code>runblack/Lionhead/LHLib/ver5.0/LHSurface</code> | <code>public: void __thiscall LHSurface::Add(void)</code> | 51 |
| 97.50% | <code>runblack/Lionhead/LHLib/ver5.0/LHMemoryLeak</code> | <code>_$E6</code> | 10 |
| 97.50% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>_$E13</code> | 10 |

## Different constant, string or symbol referenced (25)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.98% | <code>runblack/Black/Player</code> | <code>public: virtual int __thiscall GPlayer::Load(class GameOSFile &amp;)</code> | 976 |
| 99.98% | <code>runblack/Black/CreatureMentalSaveAndLoad</code> | <code>public: int __thiscall CreatureSubActionAgenda::Save(class GameOSFile &amp;)</code> | 817 |
| 99.97% | <code>runblack/Lionhead/LH3DLib/development/LH3DObject</code> | <code>public: virtual void __thiscall LH3DComplexObject::Draw(void)</code> | 1183 |
| 99.96% | <code>runblack/Black/DialogBoxOptions</code> | <code>public: virtual void __thiscall DialogBoxOptions::Init(unsigned int, unsigned int, void (__stdcall *)(int, struct SetupBox *, struct SetupControl *, int, int))</code> | 1343 |
| 99.95% | <code>runblack/Black/Creature</code> | <code>void __cdecl MakeMyCreatureReactToMusic(float)</code> | 336 |
| 99.94% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::LevelGroup::Smooth(void)</code> | 310 |
| 99.94% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::ListGame(struct GServerImplementation *, enum PEERBool, int)</code> | 848 |
| 99.93% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::LevelGroup::SmoothLightmap(void)</code> | 268 |
| 99.93% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: float __thiscall PhysOb::GetMaxCompression(struct PhysOb *, struct LHPoint &amp;)</code> | 213 |
| 99.80% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: void __thiscall LHScreen::AltTabReactivate(void)</code> | 63 |
| 99.72% | <code>runblack/Black/Creature</code> | <code>_$E419</code> | 51 |
| 99.72% | <code>runblack/Black/Creature</code> | <code>_$E473</code> | 48 |
| 99.72% | <code>runblack/Black/MagicVortex</code> | <code>_$E_005FD3C0</code> | 48 |
| 99.70% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: unsigned short * __thiscall LHScriptCommandX&lt;unsigned short&gt;::GetCommandAsText(unsigned short *)</code> | 218 |
| 99.70% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: char * __thiscall LHScriptCommandX&lt;char&gt;::GetCommandAsText(char *)</code> | 214 |
| 99.67% | <code>runblack/Black/WorshipTotem</code> | <code>public: __thiscall WorshipTotem::TChargingData::~TChargingData(void)</code> | 38 |
| 99.61% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: __thiscall LHScreen::~LHScreen(void)</code> | 147 |
| 99.58% | <code>runblack/Black/Creature</code> | <code>public: virtual void * __thiscall CreatureInfo::&#96;scalar deleting destructor'(unsigned int)</code> | 35 |
| 99.58% | <code>runblack/Black/Creature</code> | <code>public: virtual void * __thiscall DifferentCreatureInfo::&#96;scalar deleting destructor'(unsigned int)</code> | 32 |
| 99.58% | <code>runblack/Black/MagicVortex</code> | <code>public: virtual void * __thiscall GVortexInfo::&#96;scalar deleting destructor'(unsigned int)</code> | 32 |
| 99.58% | <code>runblack/Black/SpookyVoices</code> | <code>public: virtual void * __thiscall GSpookyVoiceInfo::&#96;scalar deleting destructor'(unsigned int)</code> | 32 |
| 99.58% | <code>runblack/Black/VillagerStates</code> | <code>public: virtual void * __thiscall GVillagerStateTableInfo::&#96;scalar deleting destructor'(unsigned int)</code> | 35 |
| 99.44% | <code>runblack/Black/VillagerStates</code> | <code>public: virtual float __thiscall Villager::GetImportance(void)</code> | 37 |
| 99.44% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: void __thiscall LHScreen::AltTabDeactivate(void)</code> | 32 |
| 99.38% | <code>runblack/Lionhead/LHLib/ver5.0/LHHeap2</code> | <code>public: double __thiscall Heap::GetDesireToDefragment(void) const</code> | 32 |

## Constant, size or member offset differs (5)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 100.00% | <code>runblack/Black/CreatureMentalSaveAndLoad</code> | <code>public: int __thiscall CreatureSubActionAgenda::Load(class GameOSFile &amp;)</code> | 875 |
| 99.99% | <code>runblack/Black/frontend</code> | <code>public: static void __cdecl FrontEnd::SetToolTip(unsigned short *, unsigned long)</code> | 592 |
| 99.99% | <code>runblack/Black/PCInput</code> | <code>public: void __thiscall GGame::ProcessGeorgeKey(enum LH_KEY, unsigned short)</code> | 1157 |
| 99.97% | <code>runblack/Lionhead/LH3DLib/development/LH3DIsland</code> | <code>public: static void __fastcall LowResTexture::UpdateSmallTexture(struct LandBlock *, unsigned short *, unsigned long)</code> | 2369 |
| 99.92% | <code>runblack/Black/SpookyVoices</code> | <code>public: virtual void * __thiscall GSpookyVoices::&#96;scalar deleting destructor'(unsigned int)</code> | 32 |

## Inline decision (28)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.78% | <code>runblack/Black/FrontEndSetupGame</code> | <code>public: bool __thiscall SetupOnlineLandscapes::LoadThumbnail(char *, struct SetupBox *, unsigned short *)</code> | 1408 |
| 99.66% | <code>runblack/Black/GameStats</code> | <code>public: char * __thiscall GameStatsPackage::GetDatabaseStatsString(void)</code> | 11709 |
| 99.40% | <code>runblack/Black/GameOSFile</code> | <code>public: void __thiscall GameOSFile::LoadInstance(class GameThing **)</code> | 14764 |
| 98.95% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::ReceiveChatMessage(char const *, char *, int)</code> | 1012 |
| 98.75% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::TrappedInEnclosedSpace(unsigned long, class Object **)</code> | 256 |
| 98.18% | <code>runblack/Black/FrontEndSetupGame</code> | <code>unsigned short * __cdecl get_type_string(float)</code> | 208 |
| 98.06% | <code>runblack/Black/PCMain</code> | <code>void __stdcall DrawSetupBoxes(void *)</code> | 295 |
| 97.98% | <code>runblack/Black/MobileWallHug</code> | <code>public: virtual int __thiscall MobileWallHug::Load(class GameOSFile &amp;)</code> | 781 |
| 97.81% | <code>runblack/Black/Creature</code> | <code>public: virtual __thiscall Creature::~Creature(void)</code> | 585 |
| 97.74% | <code>runblack/Black/CitadelHeart</code> | <code>public: void __thiscall CitadelHeart::DestructionSequenceProcess(void)</code> | 2156 |
| 97.46% | <code>runblack/Black/Creature</code> | <code>public: enum CREATURE_ACTION __thiscall Creature::FindSuitableActionToRemoveObstacle(class Object *)</code> | 176 |
| 97.40% | <code>runblack/Black/DrawingObject</code> | <code>public: void __thiscall OneOffSpellSeed::FaceCamera(void)</code> | 1135 |
| 97.30% | <code>runblack/Black/MagicVortex</code> | <code>public: void __thiscall LandscapeVortex::ProcessVortex(void)</code> | 1072 |
| 97.20% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHLobby</code> | <code>public: static void __cdecl LHLobby::ShutdownInternalLobbyServer(void)</code> | 412 |
| 97.05% | <code>runblack/Black/DrawingObject</code> | <code>public: virtual void __thiscall PileFood::Draw(void)</code> | 907 |
| 96.80% | <code>runblack/Black/frontend</code> | <code>public: static void __cdecl FrontEnd::Init(void)</code> | 2056 |
| 96.78% | <code>runblack/Black/PSysModifiers</code> | <code>public: bool __thiscall ER_GlintsOnTarget::ModifySubCollection(class ER_GlintsOnTarget::ParentAtomData *, class AtomCollection *) const</code> | 740 |
| 96.69% | <code>runblack/Black/PSysModifiers</code> | <code>public: virtual bool __thiscall UR_FollowTargets::ModifyAtomCollection(class AtomCollection *) const</code> | 859 |
| 96.67% | <code>runblack/Black/EditorIcon</code> | <code>public: __thiscall EditorIconRequester::~EditorIconRequester(void)</code> | 80 |
| 96.62% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::Level::DeletePointsThatLoop(void)</code> | 666 |
| 96.49% | <code>runblack/Black/Town</code> | <code>public: virtual int __thiscall Town::Load(class GameOSFile &amp;)</code> | 1903 |
| 96.47% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: long __thiscall FishRush::Draw(void)</code> | 746 |
| 96.38% | <code>runblack/Black/Game</code> | <code>void __cdecl InitStaticsValues(void)</code> | 435 |
| 96.28% | <code>runblack/Black/CreatureSubActions</code> | <code>public: int __thiscall Creature::SubStatePerformDance(void)</code> | 1488 |
| 96.09% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHLobby</code> | <code>private: enum LH_RETURN __thiscall LHLobby::ProcessInternalLobbyNewLocalLobbyList(class LHNetEvent *)</code> | 1037 |
| 95.96% | <code>runblack/Black/PSysModifiers</code> | <code>public: virtual bool __thiscall UpdateRuleShieldSpark::ModifyAtomCollection(class AtomCollection *) const</code> | 927 |
| 95.93% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::ResetUsers(class LHLobby *, class LHLobbyChannel *)</code> | 1032 |
| 95.41% | <code>runblack/Black/MagicVortex</code> | <code>public: virtual void __thiscall LandscapeVortexOut::ProcessContentsOfVortex(void)</code> | 885 |

## Stack layout only (8)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.97% | <code>runblack/Black/CreatureMentalSaveAndLoad</code> | <code>public: static class LH3DCreature * __cdecl Creature::Load3D(char *)</code> | 835 |
| 99.96% | <code>runblack/Black/Town</code> | <code>public: void __thiscall Town::SaveTown(class LHOSFile &amp;, struct MapCoords const &amp;)</code> | 681 |
| 99.93% | <code>runblack/Black/puzzlegame</code> | <code>public: void __thiscall PuzzleGame::CreateImmersionMushroomRing(int)</code> | 324 |
| 99.91% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHSession</code> | <code>public: enum LH_RETURN __thiscall LHSession::ProcessMServeCheckSumFailure(class LHNetEvent *)</code> | 585 |
| 99.89% | <code>runblack/Black/GameOSFile</code> | <code>void __cdecl LoadSaveBox(unsigned short *, bool)</code> | 626 |
| 99.84% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static void __cdecl ScriptedScreenShot::Process(void)</code> | 1533 |
| 99.81% | <code>runblack/Lionhead/LH3DLib/development/LH3DP3</code> | <code>public: static void __cdecl LH3DP3::CheckCPU(void)</code> | 96 |
| 99.80% | <code>runblack/Lionhead/LH3DLib/development/LH3DP3</code> | <code>public: static void __cdecl LH3DP3::CheckCPU(void)</code> | 96 |

## Register choice only (42)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 100.00% | <code>runblack/Black/GameStatsFrontEnd</code> | <code>public: void __thiscall StatsBox::UpdateDetails(void)</code> | 7532 |
| 99.98% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForShowFriendMyCitadel(unsigned long)</code> | 1848 |
| 99.98% | <code>runblack/Black/EditorAnim</code> | <code>public: virtual void __thiscall AnimEdit::PrssKey(enum LH_KEY, unsigned short)</code> | 1357 |
| 99.97% | <code>runblack/Black/helpdude</code> | <code>public: void __thiscall HelpDude::Draw(bool)</code> | 1983 |
| 99.96% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForSitOnTopOfHillWithFriend(unsigned long)</code> | 1646 |
| 99.96% | <code>runblack/Lionhead/LH3DLib/development/LH3DMesh</code> | <code>public: void __thiscall LH3DLODData::InitialiseDefault(struct LH3DMesh *)</code> | 3542 |
| 99.95% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHMessageServer</code> | <code>private: bool __thiscall LHMessageServer::WeHaveNoBananas(unsigned long &amp;, unsigned long &amp;)</code> | 602 |
| 99.95% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::LeaveGameState(void)</code> | 609 |
| 99.94% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::LeaveGameState(void)</code> | 630 |
| 99.94% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHDatabase</code> | <code>enum LH_RETURN __cdecl db_parse_sql_returnbuffer(char *, char ***, unsigned long *, unsigned long *)</code> | 451 |
| 99.94% | <code>runblack/Lionhead/LH3DLib/development/CAnim</code> | <code>public: __thiscall CAnim::CAnim(struct CAnim *, struct CFrame *, struct CAnim *, struct CFrame *, float)</code> | 1381 |
| 99.93% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::LevelGroup::GenerateHeightMap(float)</code> | 414 |
| 99.93% | <code>runblack/Lionhead/LHLib/ver5.0/LHDrawSprite</code> | <code>public: enum LH_RETURN __thiscall LHDraw::RegionSprite24(long, long, struct LHSprite *, struct LHRegion *, unsigned long)</code> | 1172 |
| 99.92% | <code>runblack/Lionhead/LH3DLib/development/CAnim</code> | <code>public: __thiscall CAnim::CAnim(struct CAnim *, struct CFrame *, struct CAnim *, struct CFrame *, float, struct CAnim *, struct CFrame *, float)</code> | 1868 |
| 99.92% | <code>runblack/Black/LoadingScreen</code> | <code>void __cdecl StartTipOfTheDayText(void)</code> | 421 |
| 99.91% | <code>runblack/Black/PSysRenderParticle</code> | <code>public: void __thiscall GoldenShower::Draw(void)</code> | 503 |
| 99.86% | <code>runblack/Black/CameraModeNew3</code> | <code>public: virtual void __thiscall CameraModeNew3::Reinitialise(bool)</code> | 1015 |
| 99.86% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHLobby</code> | <code>private: enum LH_RETURN __thiscall LHLobby::StartInternalMessageServer(class LHLobbyChannel *, unsigned long, enum LH_OPERATING_MODE, unsigned long, unsigned short (*const)[48], struct LH_USER_ID *const)</code> | 215 |
| 99.86% | <code>runblack/Black/Villager</code> | <code>public: void __thiscall Villager::SetStateSpeed(unsigned char)</code> | 1007 |
| 99.85% | <code>runblack/Lionhead/LHLib/ver5.0/LHDrawSprite</code> | <code>public: enum LH_RETURN __thiscall LHDraw::Pixel24(unsigned long, unsigned long, struct LHColor, unsigned long)</code> | 459 |
| 99.84% | <code>runblack/Black/puzzlegame</code> | <code>public: static int __cdecl PuzzleGame::InterfaceClickForChess(struct MapCoords const &amp;)</code> | 1066 |
| 99.84% | <code>runblack/Black/CreatureLook</code> | <code>public: int __thiscall Creature::LookAtObjectArgument(struct MapCoords *)</code> | 263 |
| 99.83% | <code>runblack/Black/VillagerForester</code> | <code>public: int __thiscall Villager::GotWoodDecideWhatToDo(void)</code> | 194 |
| 99.80% | <code>runblack/Black/VillagerCheck</code> | <code>public: int __thiscall Villager::CheckInteractWithTree(void)</code> | 138 |
| 99.78% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static struct Bitmap16B * __cdecl Bitmap16B::CreateFromTGAOnHD(char *)</code> | 136 |
| 99.76% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHSocket</code> | <code>public: virtual enum LH_RETURN __thiscall LHSocketTCP::ListenForBroadcastRequests(class LHTransportInfo *)</code> | 448 |
| 99.67% | <code>runblack/Black/Game</code> | <code>public: void __thiscall GGame::ProcessTurn(void)</code> | 845 |
| 99.67% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static void __cdecl LH3DTools::ConvertLoadOnDiscIntoCT(int, char **)</code> | 364 |
| 99.62% | <code>runblack/Black/VillagerReactionToCreature</code> | <code>public: int __thiscall Villager::FleeingFromCreatureReaction(void)</code> | 355 |
| 99.61% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHPOP3</code> | <code>private: enum LH_RETURN __thiscall LHPOP3::ScanLines(char *, long, char *, long *, bool)</code> | 394 |
| 99.55% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::UpdateDesiresFromEffect(enum EFFECT_TYPE)</code> | 80 |
| 99.52% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::Connect(void)</code> | 355 |
| 99.42% | <code>runblack/Black/GatheringInterface</code> | <code>public: static void __cdecl GatheringBox::SendPacketToPlayers(enum PACKET_TYPE, unsigned long, void *, bool)</code> | 432 |
| 99.40% | <code>runblack/Black/VillagerReaction</code> | <code>public: virtual int __thiscall Villager::ArrivesAtFoodReaction(void)</code> | 377 |
| 99.38% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>public: long __thiscall LHSystem::SetTerminate(void)</code> | 55 |
| 99.26% | <code>runblack/Lionhead/LH3DLib/development/LH3DLandscape</code> | <code>public: static void __fastcall LH3DLandscape::SetMaterials(void *)</code> | 303 |
| 99.25% | <code>runblack/Black/GatheringInterface</code> | <code>public: void __thiscall GatheringBox::UpdateFriendButton(void)</code> | 196 |
| 99.23% | <code>runblack/Black/Footpath</code> | <code>public: enum FOOTPATH_POS __thiscall GFootpath::GetNextPos(class GFootpathNode *&amp;, struct MapCoords &amp;, int)</code> | 67 |
| 99.10% | <code>runblack/Black/InterfaceAction</code> | <code>public: void __thiscall GInterface::ResetActionState(void)</code> | 168 |
| 99.00% | <code>runblack/Black/MagicCreatureSpellInfo</code> | <code>public: virtual class Spell * __thiscall GMagicCreatureSpellInfo::AllocSpell(class GameThing *) const</code> | 53 |
| 98.85% | <code>runblack/Black/MobileWallHug</code> | <code>bool __cdecl ObjectsCollide(class Object *, class Object *)</code> | 142 |
| 98.59% | <code>runblack/Black/VillagerReaction</code> | <code>public: virtual int __thiscall Villager::ArrivesAtWoodReaction(void)</code> | 422 |

## Integer instruction order (62)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.97% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: bool __thiscall LHScriptX&lt;char&gt;::LoadOneLine(class LHOSFile &amp;, char *)</code> | 190 |
| 99.97% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: bool __thiscall LHScriptX&lt;unsigned short&gt;::LoadOneLine(class LHOSFile &amp;, unsigned short *)</code> | 196 |
| 99.96% | <code>runblack/Lionhead/LH3DLib/development/LH3DIsland</code> | <code>public: static int __stdcall LH3DIsland::RayCastInternal(float, float, float, float, float, float)</code> | 2572 |
| 99.92% | <code>runblack/Black/WorshipTotem</code> | <code>public: void __thiscall WorshipTotem::TChargingData::Init(void)</code> | 145 |
| 99.92% | <code>runblack/Lionhead/LH3DLib/development/LH3DObject</code> | <code>public: void __thiscall LH3DStaticObject::DoFrozPart(float, unsigned long, struct LH3DMaterial *)</code> | 508 |
| 99.91% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static void __cdecl LH3DWetFeet::Draw(void)</code> | 443 |
| 99.88% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHNetEvent</code> | <code>public: enum LH_RETURN __thiscall LHNetEvent::DecodeMServeSuperPacket(class LHDynamicQueue&lt;class LHNetEvent *&gt; *, long *)</code> | 285 |
| 99.88% | <code>runblack/Black/Creature3D</code> | <code>public: virtual void __thiscall LH3DCreature::SetAnimTime(int, int)</code> | 343 |
| 99.80% | <code>runblack/Black/GJBaseUtils</code> | <code>public: void __thiscall GJBitmap::CopyFromOrigData(void)</code> | 269 |
| 99.80% | <code>runblack/Lionhead/LH3DLib/development/LH3DMesh</code> | <code>public: void __fastcall LH3DMesh::CalculateShadow(struct LHMatrix *, struct TShadowInfo *)</code> | 1981 |
| 99.43% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHMessageServer</code> | <code>private: enum LH_RETURN __thiscall LHMessageServer::ProcessMServeClientChecksum(class LHConnection *, class LHNetEvent *, int)</code> | 997 |
| 99.38% | <code>runblack/Lionhead/LH3DLib/development/LH3DLandscape</code> | <code>public: static void __fastcall LH3DLandscape::ProcessTextureLine128(unsigned long, unsigned short *, unsigned long, void *)</code> | 720 |
| 99.28% | <code>runblack/Black/GameOSFile</code> | <code>public: __thiscall UR_SimpleBeam::SubCollectionData::SubCollectionData(class AtomCollectionModifier const *)</code> | 55 |
| 99.28% | <code>runblack/Black/GameOSFile</code> | <code>public: __thiscall UR_Plasma::SubCollectionData::SubCollectionData(class AtomCollectionModifier const *)</code> | 55 |
| 99.26% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForRunRaceWithFriend(unsigned long)</code> | 2722 |
| 99.17% | <code>runblack/Black/CitadelHeart</code> | <code>public: virtual void __thiscall CitadelHeart::AddToRoutePlan(struct RPHolder *, class Creature *, int, void (__cdecl *)(int, struct Point2D, float, int))</code> | 930 |
| 99.11% | <code>runblack/Lionhead/LH3DLib/development/LH3DTexture</code> | <code>public: static void __fastcall LH3DTexture::SavePack(void *, char const *)</code> | 1040 |
| 99.09% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::Initialise(struct MapCoords const &amp;, class CreatureInfo const *, class GPlayer *)</code> | 828 |
| 99.03% | <code>runblack/Black/Tree</code> | <code>public: float __thiscall Tree::Grow(float, bool, bool)</code> | 754 |
| 98.99% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::Level::Fill(int, int)</code> | 597 |
| 98.99% | <code>runblack/Black/LHInetWeather</code> | <code>public: void __thiscall LHInetWeather::ProcessWeather(void)</code> | 1857 |
| 98.85% | <code>runblack/Black/VillagerCheck</code> | <code>public: int __thiscall Villager::CheckInteractWithField(void)</code> | 122 |
| 98.82% | <code>runblack/Black/VillagerCheck</code> | <code>public: int __thiscall Villager::CheckInteractWithFishFarm(void)</code> | 120 |
| 98.81% | <code>runblack/Black/VillagerCheck</code> | <code>public: int __thiscall Villager::CheckInteractWithVillager(void)</code> | 187 |
| 98.80% | <code>runblack/Lionhead/LH3DLib/development/LH3DP3</code> | <code>public: static void __fastcall LH3DP3::ProcessCellWrapper(unsigned short *, unsigned long, unsigned long, unsigned long)</code> | 32 |
| 98.70% | <code>runblack/Lionhead/LH3DLib/development/LH3DIsland</code> | <code>public: void __thiscall MeshLOD::ComputeXLine(void)</code> | 495 |
| 98.67% | <code>runblack/Lionhead/LH3DLib/development/LH3DSky</code> | <code>public: static void __cdecl LH3DSky::PostDrawSun(void)</code> | 402 |
| 98.67% | <code>runblack/Lionhead/LH3DLib/development/LH3DP3</code> | <code>public: static void __cdecl LH3DP3::CreateListPolyUnclippedWrapper(struct LandBlock *, enum LandBlock::LandMeshLOD)</code> | 32 |
| 98.67% | <code>runblack/Lionhead/LH3DLib/development/LH3DP3</code> | <code>public: static void __cdecl LH3DP3::CreateListPolyWrapper(struct LandBlock *, enum LandBlock::LandMeshLOD)</code> | 32 |
| 98.55% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static void __cdecl EclairagePublic::DrawAllFinal(void)</code> | 273 |
| 98.55% | <code>runblack/Black/CameraModeNew1</code> | <code>public: void __thiscall CameraModeNew1Controller::Init(struct LHPoint &amp;, struct LHPoint const &amp;)</code> | 504 |
| 98.54% | <code>runblack/Lionhead/LH3DLib/development/LH3DFade</code> | <code>public: static void __cdecl LH3DFade::Draw(void)</code> | 774 |
| 98.51% | <code>runblack/Lionhead/LH3DLib/development/LH3DObjectCollide</code> | <code>public: void __thiscall LH3DObjectCollide::Triangle::Init(struct LHPoint *, struct LHPoint *, struct LHPoint *)</code> | 383 |
| 98.49% | <code>runblack/Black/PSysDraw</code> | <code>public: virtual void __thiscall Particle3DObj::DrawAt(class DrawData const &amp;)</code> | 1232 |
| 98.44% | <code>runblack/Lionhead/LHLib/ver5.0/LHDrawSprite</code> | <code>public: enum LH_RETURN __thiscall LHDraw::OneColorSprite24(long, long, struct LHSprite *, struct LHColor, unsigned long)</code> | 1258 |
| 98.41% | <code>runblack/Lionhead/LH3DLib/development/LandBlock</code> | <code>public: void __thiscall LandBlock::DrawWithDynamicShadow(struct TShadowInfo *)</code> | 890 |
| 98.36% | <code>runblack/Black/GameOSFile</code> | <code>public: __thiscall UR_CloudGather::CollectionData::CollectionData(class AtomCollectionModifier const *)</code> | 79 |
| 98.11% | <code>runblack/Black/GameOSFile</code> | <code>public: __thiscall Particle3DSprite::Particle3DSprite(void)</code> | 57 |
| 97.89% | <code>runblack/Black/VillagerReactionToCreature</code> | <code>public: void __thiscall Villager::UpdateReactiveStateFromAttitudeToCreature(void)</code> | 259 |
| 97.85% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::Update3DCreatureFromAttributes(void)</code> | 345 |
| 97.83% | <code>runblack/Lionhead/LH3DLib/development/LH3DSky</code> | <code>public: static float __cdecl LH3DSky::GetSunAltitude(void)</code> | 280 |
| 97.73% | <code>runblack/Black/VillagerReaction</code> | <code>public: virtual void __thiscall Villager::UpdateHowImpressed(class Reaction *, int)</code> | 264 |
| 97.39% | <code>runblack/Black/MagicVortex</code> | <code>public: virtual void __thiscall LandscapeVortexIn::ProcessContentsOfVortex(void)</code> | 537 |
| 97.31% | <code>runblack/Black/Game</code> | <code>public: void * __thiscall GGame::DecompressPacket(class GPacket &amp;, void *)</code> | 1780 |
| 97.01% | <code>runblack/Black/LoaderAnon</code> | <code>public: __thiscall LoaderAnon::LoaderAnon(char *, char *, char *)</code> | 179 |
| 97.00% | <code>runblack/Black/CreatureSubActions</code> | <code>public: int __thiscall Creature::SubStateInitiateThrowInPile(void)</code> | 433 |
| 96.87% | <code>runblack/Black/CreaturePhysical</code> | <code>public: __thiscall CreaturePhysical::CreaturePhysical(struct MapCoords const &amp;, unsigned short, class CreatureInfo const *, class Creature *)</code> | 471 |
| 96.86% | <code>runblack/Black/MobileWallHug</code> | <code>public: void __thiscall CircleHugInfo::FetchObjectFromCircHugInfo(struct NewCollide::Obj *, struct CircleHugInfo::ResolutionInfoT &amp;)</code> | 398 |
| 96.69% | <code>runblack/Black/Town</code> | <code>public: void __thiscall Town::UpdateAggressor(class EffectValues const &amp;, float)</code> | 384 |
| 96.56% | <code>runblack/Black/PSysRenderParticle</code> | <code>public: void __thiscall RenderParticleGameObject::StopFlying(void)</code> | 200 |
| 96.55% | <code>runblack/Lionhead/LH3DLib/development/LH3DSRAMTex</code> | <code>public: void __thiscall LH3DSRAMTex::Copy(unsigned short *, long, long)</code> | 156 |
| 96.25% | <code>runblack/Black/CreatureLook</code> | <code>public: int __thiscall Creature::LookFromSideToSide(struct MapCoords *)</code> | 354 |
| 95.90% | <code>runblack/Black/PSysRenderParticle</code> | <code>public: __thiscall DrawOffsetDecay::DrawOffsetDecay(struct LHPoint const &amp;)</code> | 85 |
| 95.81% | <code>runblack/Black/PlayerProfile</code> | <code>public: static int __cdecl PlayerProfile::GetProfileIdx(unsigned short *)</code> | 160 |
| 95.71% | <code>runblack/Black/TownStats</code> | <code>public: void __thiscall TownStats::SetToZero(void)</code> | 225 |
| 95.69% | <code>runblack/Black/MobileWallHug</code> | <code>public: int __thiscall MobileWallHug::MoveToCircleHug(void)</code> | 646 |
| 95.61% | <code>runblack/Lionhead/LHLib/ver5.0/LHSurface</code> | <code>public: enum LH_RETURN __thiscall LHSurface::CopySurface(struct LHRegion *, struct LHCoord *, struct IDirectDrawSurface7*, enum LH_COPY_DIRECTION, int)</code> | 245 |
| 95.46% | <code>runblack/Black/PSysRenderParticle</code> | <code>public: virtual __thiscall RenderParticleGameObject::~RenderParticleGameObject(void)</code> | 158 |
| 95.45% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>int __cdecl LHResetMSWindow(unsigned short, unsigned short)</code> | 258 |
| 95.24% | <code>runblack/Black/CreatureAction</code> | <code>public: float __thiscall Creature::HowNearIsCamera(class CreaturePlan &amp;)</code> | 155 |
| 95.10% | <code>runblack/Black/GSLobbybox</code> | <code>void __cdecl EncodeBlock(char const *, char *, int)</code> | 131 |
| 95.00% | <code>runblack/Black/FootBall</code> | <code>public: __thiscall Football::Football(struct MapCoords const &amp;, class GAbodeInfo const *, class Town *, float, float, float, int)</code> | 228 |

## x87 operand or instruction order (56)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 100.00% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::DoBlendedAction(void)</code> | 2171 |
| 99.99% | <code>runblack/Lionhead/LH3DLib/development/CAnim</code> | <code>public: __thiscall CAnim::CAnim(struct CAnim *, struct RemapInfo *, struct CFrame *, struct CFrame *, float)</code> | 2146 |
| 99.99% | <code>runblack/Black/DrawingObject</code> | <code>public: virtual void __thiscall Animal::Draw(void)</code> | 586 |
| 99.99% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::DoPointAction(bool)</code> | 702 |
| 99.99% | <code>runblack/Black/CameraModeFollow</code> | <code>public: virtual void __thiscall CameraModeFollow::Update(void)</code> | 3622 |
| 99.99% | <code>runblack/Black/MobileWallHug</code> | <code>public: void __thiscall IntersectIntervalCircle&lt;0&gt;::Init(struct ObjectCircleIterator &amp;, float, struct Point2D const &amp;, struct Point2D const &amp;, struct Point2D const &amp;)</code> | 486 |
| 99.99% | <code>runblack/Black/MobileWallHug</code> | <code>public: void __thiscall IntersectIntervalCircle&lt;1&gt;::Init(struct ObjectCircleIterator &amp;, float, struct Point2D const &amp;, struct Point2D const &amp;, struct Point2D const &amp;)</code> | 484 |
| 99.96% | <code>runblack/Lionhead/LH3DLib/development/LH3DBoundingBox</code> | <code>public: int __thiscall LH3DBoundingBox::CheckRegionOnScreen(class LH3DObject *)</code> | 831 |
| 99.96% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: void __thiscall FallingRoot::Reset(void)</code> | 167 |
| 99.95% | <code>runblack/Black/CitadelHeart</code> | <code>public: int __thiscall CitadelHeart::GetSpecialPos(unsigned long, float, struct MapCoords *)</code> | 658 |
| 99.94% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::BuildFromMesh(struct LH3DMesh *)</code> | 1179 |
| 99.90% | <code>runblack/Lionhead/LH3DLib/development/LHMatrix</code> | <code>public: void __thiscall LHMatrix::SetInverse(void)</code> | 457 |
| 99.87% | <code>runblack/Black/PSysModifiers</code> | <code>public: static void __cdecl GJUtils::Linterp(class PosScaleRotation const &amp;, class PosScaleRotation const &amp;, float, class PosScaleRotation *)</code> | 694 |
| 99.81% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: void __thiscall FishRush::PaulNet::PreDraw(void)</code> | 405 |
| 99.77% | <code>runblack/Lionhead/LH3DLib/development/LandBlock</code> | <code>public: void __thiscall LandBlock::ComputeInfo(void)</code> | 2832 |
| 99.70% | <code>runblack/Black/CameraModeNew3</code> | <code>public: static void __stdcall CameraModeNew3::tricondraw(void *)</code> | 845 |
| 99.57% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForGetFriendToGiveMeFish(unsigned long)</code> | 3193 |
| 99.55% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: int __thiscall PhysOb::GetImpactPoint(struct LHPoint &amp;, struct LHPoint &amp;, float, struct LHPoint &amp;, struct LHPoint &amp;)</code> | 900 |
| 99.52% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::UpdateForces(void)</code> | 1001 |
| 99.46% | <code>runblack/Black/Town</code> | <code>public: void __thiscall Town::ShuffleVillagersAroundAbodes(void)</code> | 627 |
| 99.37% | <code>runblack/Black/GroupBehaviour</code> | <code>public: static void __cdecl GroupBehaviour::CalculateDancePosition(struct MapCoords const &amp;, struct MapCoords *, class DanceGroup *, unsigned long)</code> | 679 |
| 99.35% | <code>runblack/Black/ControlHand</code> | <code>public: virtual void __thiscall CHand::PrepareForDrawing(void)</code> | 1550 |
| 99.31% | <code>runblack/Lionhead/LH3DLib/development/LH3DSprite</code> | <code>public: void __thiscall LH3DSprite::Draw(void)</code> | 1844 |
| 99.24% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>void __fastcall TransformVector(struct LHMatrix const &amp;, struct LHPoint &amp;, struct LHPoint const &amp;)</code> | 77 |
| 99.18% | <code>runblack/Black/PSysTornado</code> | <code>public: void __thiscall UR_Tornado::UpdateBaseAndTopPoints(void) const</code> | 1234 |
| 99.12% | <code>runblack/Black/PlayerComputerCreature</code> | <code>public: int __thiscall GComputerPlayer::ThrowFoodAtCreature(class CPDesireNode &amp;)</code> | 785 |
| 99.11% | <code>runblack/Lionhead/LH3DLib/development/MeshIntersect</code> | <code>public: static int __cdecl MeshIntersect::GetImpactPoint(struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, struct MeshIntersectData *)</code> | 977 |
| 99.10% | <code>runblack/Black/Effect</code> | <code>public: int __thiscall EffectValues::ApplyEffectToMapPos(struct MapCoords const &amp;)</code> | 808 |
| 99.00% | <code>runblack/Black/Town</code> | <code>public: struct MapCoords __thiscall Town::GetCongregationPos(void)</code> | 650 |
| 98.91% | <code>runblack/Black/PSysModifiers</code> | <code>public: virtual void __thiscall UR_FireWorkSimple::ModifyAtomCore(class AtomCore *) const</code> | 1037 |
| 98.88% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForHangAroundAtHome(unsigned long)</code> | 2046 |
| 98.83% | <code>runblack/Lionhead/LH3DLib/development/LH3DMesh</code> | <code>public: int __fastcall LH3DMesh::DrawLightMap(struct SubMeshDrawData *, int, int, int, int, bool)</code> | 3536 |
| 98.76% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>void __cdecl DrawAndClip2D(enum _D3DPRIMITIVETYPE, unsigned long, struct Vertex3D *, unsigned long, unsigned short *, unsigned long)</code> | 626 |
| 98.56% | <code>runblack/Black/PCMain</code> | <code>void __cdecl PlayLogoScreens(void)</code> | 1057 |
| 98.56% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::FillPositionMatrixGameFriendly(struct LHMatrix &amp;)</code> | 182 |
| 98.55% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: void __thiscall TouchMyEdge::PostDraw(void)</code> | 310 |
| 98.50% | <code>runblack/Black/CameraModeFree</code> | <code>public: virtual void __thiscall CameraModeFree::Update(void)</code> | 1666 |
| 98.39% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::DoStaticAction(void)</code> | 1364 |
| 98.34% | <code>runblack/Black/CreatureSubActions</code> | <code>public: int __thiscall Creature::SubStatePerformSwapMindWithOtherCreature(void)</code> | 809 |
| 98.28% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::SetUpPos(void)</code> | 976 |
| 98.22% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::OutputCreatureInformation(void)</code> | 1339 |
| 98.15% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::CheckVFaces(struct PhysOb *)</code> | 761 |
| 98.08% | <code>runblack/Black/CameraModeNew3</code> | <code>public: void __thiscall CameraModeNew3::DragFocusOntoLand(struct LHPoint &amp;, struct LHPoint &amp;)</code> | 325 |
| 97.98% | <code>runblack/Lionhead/LH3DLib/development/MeshIntersect</code> | <code>public: void __thiscall MeshIntersect::GetWorldPositionInwardNormalAndAverageMatrix(struct LH3DMesh *, struct LHMatrix const *, struct LHPoint *, struct LHPoint *, struct LHMatrix *)</code> | 1025 |
| 97.71% | <code>runblack/Black/PSysRenderParticle</code> | <code>public: void __thiscall Chain::GetUVs(long, long, struct UVCoord *, struct UVCoord *, struct UVCoord *, struct UVCoord *) const</code> | 306 |
| 97.64% | <code>runblack/Lionhead/LH3DLib/development/CollideBox</code> | <code>public: void __thiscall CollideBox::DrawBox(struct LH3DColor *)</code> | 681 |
| 97.40% | <code>runblack/Black/Creature</code> | <code>public: virtual float __thiscall Creature::GetImpressiveValue(class Living *, class Reaction *)</code> | 203 |
| 97.25% | <code>runblack/Lionhead/LH3DLib/development/LH3DWater</code> | <code>public: static void __fastcall LH3DWater::Transform(struct LHPoint *, long)</code> | 307 |
| 97.18% | <code>runblack/Black/Creature3D</code> | <code>int __cdecl DoesPosIntersectAnyVertices(struct LHPoint const &amp;, float, class Object *)</code> | 395 |
| 97.06% | <code>runblack/Lionhead/LH3DLib/development/MeshIntersect</code> | <code>public: static int __cdecl MeshIntersect::GetImpactPointAlex(struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, struct MeshIntersectData *, float)</code> | 1369 |
| 96.84% | <code>runblack/Black/VillagerReaction</code> | <code>public: virtual void __thiscall Villager::SetupReactToMagicShield(class GameThingWithPos *, class Reaction *)</code> | 414 |
| 96.83% | <code>runblack/Black/CreatureReaction</code> | <code>public: virtual void __thiscall Creature::SetupReactToHandPickUp(class GameThingWithPos *, class Reaction *)</code> | 277 |
| 96.80% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: __thiscall InfluenceCircle::InfluenceCircle(long, struct LHPoint const &amp;, float)</code> | 1481 |
| 95.74% | <code>runblack/Black/VillagerReactionToCreature</code> | <code>public: int __thiscall Villager::PerformInspectCreatureReaction(void)</code> | 140 |
| 95.54% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::ZeroForces(void)</code> | 660 |
| 95.29% | <code>runblack/Lionhead/LH3DLib/development/LH3DCitadel</code> | <code>public: virtual void __thiscall LH3DCitadel::InitTemple(struct LHPoint *, float, unsigned long)</code> | 653 |

## Operands only, several kinds (20)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.98% | <code>runblack/Black/frontend</code> | <code>public: static void __stdcall ProfileEditor::ControlCallback(int, struct SetupBox *, struct SetupControl *, int, int)</code> | 3228 |
| 99.98% | <code>runblack/Lionhead/LH3DLib/development/LH3DTexture</code> | <code>public: void __thiscall LH3DTexture::DrawPlayerSymbol(unsigned char *, struct LH3DColor *, float, float, float)</code> | 1251 |
| 99.97% | <code>runblack/Lionhead/LH3DLib/development/MeshIntersect</code> | <code>public: int __thiscall MeshIntersect::GetNearestIntersection(struct LH3DMesh *, struct LHMatrix const *, struct LHPoint *, struct LHPoint *, bool, struct LHPoint *, struct LHPoint *, bool)</code> | 2554 |
| 99.94% | <code>runblack/Black/CameraModeNew1</code> | <code>public: int __thiscall CameraModeNew1Controller::GetGroundPointFromScreen(struct LHCoord const &amp;, float *, float *)</code> | 311 |
| 99.93% | <code>runblack/Black/Game</code> | <code>public: int __thiscall GGame::Init(void)</code> | 3012 |
| 99.93% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHMessageServer</code> | <code>public: virtual enum LH_RETURN __thiscall LHMessageServer::AddConnection(class LHConnectionServer::LHServerPlayer *)</code> | 573 |
| 99.92% | <code>runblack/Black/frontend</code> | <code>public: static void __stdcall NewProfileBox::ControlCallback(int, struct SetupBox *, struct SetupControl *, int, int)</code> | 676 |
| 99.89% | <code>runblack/Lionhead/LH3DLib/development/LH3DLandscape</code> | <code>public: static void __fastcall LH3DLandscape::BlendCountry(unsigned short *, unsigned long, unsigned short *, unsigned long, unsigned short *, unsigned long, unsigned short *, unsigned long)</code> | 647 |
| 99.85% | <code>runblack/Black/frontend</code> | <code>public: virtual void __thiscall LoginBox::InitControls(void)</code> | 1571 |
| 99.73% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: int __thiscall LHScreen::Lock(unsigned long)</code> | 193 |
| 99.72% | <code>runblack/Lionhead/LH3DLib/development/LH3DShadow</code> | <code>public: long __thiscall TShadowInfo::CalcShadow_World(struct LHPoint &amp;)</code> | 442 |
| 99.70% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: void __thiscall LHScreen::ResetDisplay(void)</code> | 171 |
| 99.67% | <code>runblack/Black/VillagerReaction</code> | <code>public: int __thiscall Villager::InitialiseBewilderedByMagicTreeReaction(void)</code> | 170 |
| 99.65% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::SendMessageA(void)</code> | 414 |
| 99.61% | <code>runblack/Black/SpookyVoices</code> | <code>_$E9</code> | 48 |
| 99.56% | <code>runblack/Black/PSysRenderParticle</code> | <code>public: virtual void __thiscall DrawOffsetLT::SetRefPos(struct LHPoint const &amp;, float)</code> | 131 |
| 99.39% | <code>runblack/Lionhead/LHLib/ver5.0/LHMemoryLeak</code> | <code>public: void __thiscall LHMemoryLeak::LogDeletion(char const *, int, void *)</code> | 315 |
| 99.21% | <code>runblack/Black/CameraModeNew3</code> | <code>public: virtual void __thiscall CameraModeNew3::SetupVia(struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, float)</code> | 312 |
| 98.75% | <code>runblack/Black/CreatureMentalDesireSource</code> | <code>public: void __thiscall CreatureDesires::InitialiseSources(void)</code> | 256 |
| 98.61% | <code>runblack/Lionhead/LHLib/ver5.0/LHSurface</code> | <code>public: struct LHSurface * __thiscall LHSurface::Remove(void)</code> | 56 |

## Same opcodes, registers and other operands differ (22)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.91% | <code>runblack/Black/ExtraFeatures</code> | <code>bool __cdecl BWCheckFeatureIsEnabled(struct FeatureTableEntry *)</code> | 317 |
| 99.50% | <code>runblack/Black/frontend</code> | <code>public: void __thiscall LoginBox::DoLogin(void)</code> | 2332 |
| 99.31% | <code>runblack/Black/CameraModeNew3</code> | <code>public: void __thiscall CameraModeNew3::UpdateClickParams(struct LHPoint &amp;, struct LHPoint &amp;, bool)</code> | 1483 |
| 99.31% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: int __thiscall DansLesNuages::Draw(void)</code> | 817 |
| 99.18% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHDatabase</code> | <code>enum DBSTATUS __cdecl db_get_status_async(struct DBInfo *)</code> | 797 |
| 99.06% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForThrowStonesInTheSeaWithFriend(unsigned long)</code> | 3549 |
| 98.81% | <code>runblack/Black/VillagerReactionToCreature</code> | <code>public: void __thiscall Villager::CalculateNearestFreeDestination(struct MapCoords *)</code> | 325 |
| 98.81% | <code>runblack/Lionhead/LH3DLib/development/LH3DP3</code> | <code>public: static void __fastcall LH3DP3::DrawTShadowAlpha(int)</code> | 368 |
| 98.51% | <code>runblack/Black/Villager</code> | <code>public: virtual unsigned int __thiscall Villager::SaveObject(class LHOSFile &amp;, struct MapCoords const *)</code> | 510 |
| 98.23% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: __thiscall CheveauxDeFeu::CheveauxDeFeu(struct LHPoint *, struct LHPoint *, struct LH3DMaterial *)</code> | 946 |
| 98.10% | <code>runblack/Black/CameraModeNew3</code> | <code>public: virtual void __thiscall CameraModeNew3::ProcessKeyMovement(unsigned short)</code> | 1443 |
| 97.50% | <code>runblack/Black/HandStateGrain</code> | <code>void __cdecl t_spline(class GJArray&lt;class KPSI_Element&lt;float&gt; &gt; &amp;, long, float, float)</code> | 599 |
| 97.50% | <code>runblack/Lionhead/LH3DLib/development/LH3DWeather</code> | <code>public: static struct WeatherInfo __cdecl LH3DAtmos::GetWeather(struct LHPoint const &amp;, int)</code> | 215 |
| 97.27% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHHttp</code> | <code>public: enum LH_RETURN __thiscall LHHttp::GetUntilCRLF(char *, unsigned long *)</code> | 263 |
| 97.26% | <code>runblack/Black/CameraModeNew3</code> | <code>public: virtual void __thiscall CameraModeNew3::Initialise(void)</code> | 684 |
| 96.76% | <code>runblack/Black/LoadingScreen</code> | <code>void __cdecl DrawLoading(float, float)</code> | 3784 |
| 96.47% | <code>runblack/Black/Villager</code> | <code>public: static int __cdecl GVillagerInfo::GetInfoFromText(char *)</code> | 190 |
| 96.07% | <code>runblack/Black/GameStatsFrontEnd</code> | <code>public: virtual void __thiscall MultiplayerConditionBox::InitControls(void)</code> | 577 |
| 95.89% | <code>runblack/Lionhead/LH3DLib/development/LH3DLandscape</code> | <code>public: static class LH3DObject * __cdecl LH3DLandscape::GetNextEnum(void)</code> | 160 |
| 95.60% | <code>runblack/Lionhead/LH3DLib/development/LH3DSRAMTex</code> | <code>public: static int __cdecl LH3DSRAMTex::Open(void)</code> | 59 |
| 95.33% | <code>runblack/Lionhead/LHLib/ver5.0/LHHeap2</code> | <code>public: int __thiscall UniqueKeyHeap::Alloc(struct timcheck *)</code> | 155 |
| 95.11% | <code>runblack/Lionhead/LH3DLib/development/LH3DLandscape</code> | <code>public: static int __fastcall LH3DLandscape::ProcessTextureInBackground(unsigned short *, unsigned long, void *)</code> | 333 |

## Different instructions, small (47)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.80% | <code>runblack/Black/CreatureDirectControl</code> | <code>public: int __thiscall Creature::ForceActOnObject(class Object *)</code> | 1129 |
| 99.72% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::RespondToEmergencies(void)</code> | 780 |
| 99.65% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::LevelGroup::PlaceTowns(char *, float)</code> | 537 |
| 99.65% | <code>runblack/Black/CameraEditor</code> | <code>public: virtual void __thiscall GCameraEditor::StringFunction(long, char *, int)</code> | 952 |
| 99.61% | <code>runblack/Black/CreatureMentalBelief</code> | <code>public: virtual void __thiscall CreatureBeliefAboutVillager::UpdateAttributes(class Creature *, class GameThingWithPos *, class GPlayer *)</code> | 448 |
| 99.56% | <code>runblack/Lionhead/LH3DLib/development/LH3DIsland</code> | <code>public: static void __cdecl LH3DIsland::CreateCommonPart(void)</code> | 871 |
| 99.50% | <code>runblack/Black/DanceKey</code> | <code>public: virtual int __thiscall DanceKeyAction::Save(class GameOSFile &amp;)</code> | 379 |
| 99.37% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHFileDownload</code> | <code>public: enum LH_FILE_DOWNLOAD_RETURNS __thiscall LHFileDownload::Refresh(void)</code> | 1777 |
| 99.34% | <code>runblack/Black/CreatureSpell</code> | <code>public: int __thiscall Creature::CastSpellAtPos(enum MAGIC_TYPE, struct MapCoords const &amp;, float, int)</code> | 900 |
| 99.33% | <code>runblack/Black/PSysModifiers</code> | <code>public: virtual void __thiscall UR_SphereSurfaceTracer::ModifyAtomCore(class AtomCore *) const</code> | 801 |
| 99.33% | <code>runblack/Black/Creature</code> | <code>public: int __thiscall Creature::HasAChanceOfCatching(class GameThingWithPos *, class PhysicsObject *)</code> | 501 |
| 99.23% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::UpdateOnCompletion(void)</code> | 550 |
| 99.18% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static struct EclairagePublic * __cdecl EclairagePublic::Create(struct LHPoint *, long)</code> | 470 |
| 99.12% | <code>runblack/Black/SoundMap</code> | <code>public: void __thiscall GSoundMap::CalculateAtmosVolumes(struct MapCoords const &amp;)</code> | 1194 |
| 99.03% | <code>runblack/Black/VillagerHousewife</code> | <code>public: int __thiscall Villager::HousewifeArrivesAtStoragePit(void)</code> | 308 |
| 98.99% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: enum LH_RETURN __thiscall LHDLL::UnLoad(void)</code> | 318 |
| 98.97% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::Level::GenerateKnots(int)</code> | 452 |
| 98.93% | <code>runblack/Black/Game</code> | <code>public: __thiscall GGame::GGame(void)</code> | 1494 |
| 98.88% | <code>runblack/Black/PlayerComputerCreature</code> | <code>public: int __thiscall GComputerPlayer::ForceCreatureToDefendTown(class CPDesireNode &amp;)</code> | 175 |
| 98.85% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: __thiscall Fish::Fish(struct LHPoint *)</code> | 408 |
| 98.84% | <code>runblack/Black/Player</code> | <code>public: void __thiscall GPlayer::Process(void)</code> | 813 |
| 98.74% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: enum LH_RETURN __thiscall LHDLL::Write(class LHNetEvent *)</code> | 266 |
| 98.72% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: class LHNetEvent * __thiscall LHDLL::Read(unsigned long)</code> | 261 |
| 98.70% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: enum LH_RETURN __thiscall LHDLL::LookIn(void)</code> | 481 |
| 98.69% | <code>runblack/Black/FishFarm</code> | <code>public: virtual void __thiscall FishFarm::CallVirtualFunctionsForCreation(struct MapCoords const &amp;)</code> | 699 |
| 98.66% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: enum LH_RETURN __thiscall LHDLL::Initialise(void)</code> | 476 |
| 98.66% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: enum LH_RETURN __thiscall LHDLL::UnInitialise(void)</code> | 476 |
| 98.65% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::GetRunAwayPoint(struct LHPoint const &amp;, struct LHPoint *)</code> | 671 |
| 98.63% | <code>runblack/Black/CitadelHeart</code> | <code>public: void __thiscall CitadelHeart::DrawBeam(void)</code> | 467 |
| 98.59% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: void __thiscall LHDLL::Reset(void)</code> | 240 |
| 98.28% | <code>runblack/Lionhead/LH3DLib/development/LH3DCitadel</code> | <code>public: virtual int __fastcall LH3DCitadel::GetExtraPos(long, struct LHMatrix *)</code> | 414 |
| 98.03% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::Level::GenerateLevelVectors(void)</code> | 443 |
| 97.87% | <code>runblack/Black/VillagerStates</code> | <code>public: int __thiscall Villager::SitAndChillout(void)</code> | 141 |
| 97.68% | <code>runblack/Black/VillagerReaction</code> | <code>public: int __thiscall Villager::GoToTeleportReaction(void)</code> | 130 |
| 97.65% | <code>runblack/Black/Footpath</code> | <code>public: class GFootpath * __thiscall GFootpathLink::GetNearestPathToQuick(struct MapCoords const &amp;, struct MapCoords const &amp;, float, int &amp;, class GFootpathNode **)</code> | 234 |
| 97.60% | <code>runblack/Black/VillagerReaction</code> | <code>public: int __thiscall Villager::GoTowardsDeadPerson(void)</code> | 266 |
| 97.51% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static void __cdecl HowManyPeople::Draw(long, long, struct LHPoint *)</code> | 680 |
| 97.50% | <code>runblack/Black/Footpath</code> | <code>public: class GFootpath * __thiscall GFootpathLink::GetNearestPathTo(struct MapCoords const &amp;, struct MapCoords const &amp;, float, int &amp;, class GFootpathNode **)</code> | 212 |
| 97.41% | <code>runblack/Black/PSysModifiers</code> | <code>public: virtual void __thiscall AR_FadeOutOnceConditionTrue::ModifyAtomCore(class AtomCore *) const</code> | 314 |
| 96.97% | <code>runblack/Black/VillagerFireman</code> | <code>public: int __thiscall Villager::SetupOnFire(class FireEffect *)</code> | 108 |
| 96.82% | <code>runblack/Lionhead/LHLib/ver5.0/LHWin</code> | <code>public: void __thiscall LHKeyboard::ProcessKeyboard(unsigned int, int)</code> | 307 |
| 96.59% | <code>runblack/lib/amaths/AMaths</code> | <code>_am_pow_ss@32</code> | 416 |
| 96.23% | <code>runblack/Black/Town</code> | <code>public: bool __thiscall Town::GetHighestTownEffectMagicAndPhysical(float &amp;, float &amp;, float &amp;)</code> | 225 |
| 95.65% | <code>runblack/Lionhead/LH3DLib/development/LH3DShadow</code> | <code>public: void __fastcall TShadowInfo::renderbuffer(unsigned short *, long)</code> | 108 |
| 95.44% | <code>runblack/Lionhead/LHLib/ver5.0/LHMouse</code> | <code>public: int __thiscall LHMouse::SetSpriteFlags(unsigned long)</code> | 128 |
| 95.15% | <code>runblack/Black/GJSpline</code> | <code>public: static float __cdecl GJUtils::Spline(float, int, float *)</code> | 209 |
| 95.00% | <code>runblack/lib/amaths/AMaths</code> | <code>_am_sincos_eps@24</code> | 240 |

## Different instructions, larger (96)

| Report match | Unit | Function | Target bytes |
| ---: | --- | --- | ---: |
| 99.87% | <code>runblack/Black/puzzlegame</code> | <code>public: void __thiscall PuzzleGame::Process(void)</code> | 5752 |
| 99.79% | <code>runblack/Black/Game</code> | <code>public: void __thiscall GGame::Process3dEngine(void)</code> | 2657 |
| 99.78% | <code>runblack/Black/SpreadEffect</code> | <code>public: void __thiscall FireEffect::Process(void)</code> | 2396 |
| 99.55% | <code>runblack/Black/Lobbybox</code> | <code>public: void __thiscall LobbyBox::ProcessNetEvents(int, int, struct SetupBox *)</code> | 3977 |
| 99.54% | <code>runblack/Black/PCInput</code> | <code>public: void __thiscall GGame::ProcessKey(enum LH_KEY, unsigned short)</code> | 2026 |
| 99.52% | <code>runblack/Black/Creature3D</code> | <code>public: virtual void __thiscall LH3DCreature::UpdateTime(int)</code> | 3740 |
| 99.47% | <code>runblack/Black/DrawingObject</code> | <code>public: virtual void __thiscall Scaffold::DrawInHand(class GInterfaceStatus *)</code> | 1184 |
| 99.36% | <code>runblack/Black/GatheringInterface</code> | <code>public: virtual void __thiscall GatheringBox::Init(unsigned int, unsigned int, void (__stdcall *)(int, struct SetupBox *, struct SetupControl *, int, int))</code> | 4199 |
| 99.26% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: void __thiscall SuperVillager::Draw(void)</code> | 2318 |
| 99.18% | <code>runblack/Black/Footpath</code> | <code>public: static void __cdecl GFootpath::SendFootpathsAroundObsticle(float, struct MapCoords const &amp;)</code> | 2563 |
| 99.14% | <code>runblack/Black/HandStateNormal</code> | <code>void __cdecl ObtainRequiredHandPosition(class CHand *, float, float, float &amp;, struct LHPoint &amp;, struct LHPoint &amp;, int &amp;, bool, bool)</code> | 4911 |
| 99.01% | <code>runblack/Black/CameraModeNew3</code> | <code>public: virtual void __thiscall CameraModeNew3::FlyToPosFoc(struct LHPoint &amp;, struct LHPoint &amp;, float)</code> | 441 |
| 98.95% | <code>runblack/Black/PSysDraw</code> | <code>public: virtual void __thiscall RenderParticleGJMesh::DrawAt(class DrawData const &amp;)</code> | 2607 |
| 98.91% | <code>runblack/Lionhead/LH3DLib/development/RPlan</code> | <code>public: void __thiscall RPlan::GameTurnUpdate(int)</code> | 2111 |
| 98.87% | <code>runblack/Black/CreatureMentalBelief</code> | <code>public: class CreatureBelief * __thiscall Creature::AddBeliefAboutAssociatedObject(class CreatureBelief *)</code> | 565 |
| 98.83% | <code>runblack/Black/LivingProjectile</code> | <code>public: int __thiscall Living::PerformDance(struct MapCoords const &amp;, unsigned char, unsigned long)</code> | 852 |
| 98.80% | <code>runblack/Lionhead/LH3DLib/development/LH3DIsland</code> | <code>public: static void __cdecl LH3DIsland::LoadFromDisk(char *)</code> | 661 |
| 98.77% | <code>runblack/Black/Landscape</code> | <code>public: unsigned int __thiscall GLandscape::Draw(void)</code> | 3608 |
| 98.70% | <code>runblack/zlib/infblock</code> | <code>_inflate_blocks</code> | 3263 |
| 98.58% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: enum LH_RETURN __thiscall LHDLL::Load(void (__cdecl *)(void *))</code> | 2166 |
| 98.55% | <code>runblack/Lionhead/LHDLL/ver1.0/LHDLL</code> | <code>public: void __thiscall LHLinkedList&lt;class LHDLL *&gt;::Remove(class LHDLL *, bool)</code> | 1202 |
| 98.46% | <code>runblack/Black/Tree</code> | <code>public: virtual unsigned int __thiscall Tree::ApplyThisToObject(class GInterfaceStatus *, class Object *, struct GestureSystemPacketData *)</code> | 556 |
| 98.44% | <code>runblack/Lionhead/LH3DLib/development/LH3DObjectCollide</code> | <code>public: static class LH3DObjectCollide * __cdecl LH3DObjectCollide::Create(class LH3DObject *)</code> | 1171 |
| 98.43% | <code>runblack/Black/CameraModeCitadel</code> | <code>public: virtual void __thiscall CameraModeCitadel::Restart(void)</code> | 736 |
| 98.37% | <code>runblack/Black/CreatureSpell</code> | <code>public: int __thiscall Creature::CastSpellOnObject(enum MAGIC_TYPE, class Object *, float, int)</code> | 1189 |
| 98.35% | <code>runblack/zlib/infcodes</code> | <code>_inflate_codes</code> | 1919 |
| 98.27% | <code>runblack/Lionhead/LH3DLib/development/LH3DCitadel</code> | <code>public: virtual int __fastcall LH3DCitadel::GetExtraPos(long, struct LHPoint *) const</code> | 490 |
| 98.26% | <code>runblack/Lionhead/LH3DLib/development/LH3DSky</code> | <code>public: static void __cdecl LH3DSky::Draw(void)</code> | 1691 |
| 98.21% | <code>runblack/Lionhead/LH3DLib/development/LH3DEye</code> | <code>private: void __thiscall LH3DEye::DrawPaupe(long, struct LHMatrix *, struct LHMatrix *)</code> | 348 |
| 98.19% | <code>runblack/Black/Creature</code> | <code>public: virtual unsigned int __thiscall Creature::ProcessState(void)</code> | 3490 |
| 98.02% | <code>runblack/Black/PSysModifiers</code> | <code>public: virtual bool __thiscall CreateRuleFusedSphericalExplode::ModifyAtomCollection(class AtomCollection *) const</code> | 497 |
| 97.97% | <code>runblack/Black/Villager</code> | <code>public: __thiscall Villager::Villager(struct MapCoords const &amp;, class GVillagerInfo const *, unsigned int, int)</code> | 457 |
| 97.96% | <code>runblack/Black/frontend</code> | <code>public: static void __stdcall LoginBox::ControlCallback(int, struct SetupBox *, struct SetupControl *, int, int)</code> | 1625 |
| 97.95% | <code>runblack/Lionhead/LH3DLib/development/CollideBox</code> | <code>public: int __thiscall CollideBox::GetImpactPoint(struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;)</code> | 1051 |
| 97.94% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForShowFriendDestructiveSpell(unsigned long)</code> | 1623 |
| 97.93% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static void __cdecl LH3DInBuild::Draw(void)</code> | 918 |
| 97.90% | <code>runblack/Lionhead/LH3DLib/development/LH3DWeather</code> | <code>public: static void __cdecl LH3DAtmos::UpdateGlow(void)</code> | 1156 |
| 97.86% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::PlayASoundEffect(long, long, bool)</code> | 987 |
| 97.83% | <code>runblack/Lionhead/LHLib/ver5.0/LHDrawSprite</code> | <code>public: enum LH_RETURN __thiscall LHDraw::Sprite24To16(long, long, struct LHSprite *, unsigned long, class LHPixel16*, unsigned long)</code> | 1565 |
| 97.74% | <code>runblack/Black/CitadelHeart</code> | <code>public: void __thiscall CitadelHeart::DrawCreaturePen(void)</code> | 1152 |
| 97.72% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: long __thiscall LHScriptX&lt;unsigned short&gt;::GetNextWord(unsigned short **, unsigned short *, unsigned char *)</code> | 665 |
| 97.66% | <code>runblack/Black/CreatureAction</code> | <code>public: int __thiscall CreatureAgenda::ConstructSubActionsForKissFriend(unsigned long)</code> | 1473 |
| 97.60% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHPOP3</code> | <code>enum LH_RETURN __cdecl lookfordecoding(char *, char *, long *)</code> | 187 |
| 97.56% | <code>runblack/Black/CreatureMentalSaveAndLoad</code> | <code>public: void __thiscall CreatureMental::SaveMind(class Archive &amp;)</code> | 1556 |
| 97.50% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHNetEvent</code> | <code>public: enum LH_RETURN __thiscall LHNetEvent::RawDecode(char *, char *)</code> | 584 |
| 97.49% | <code>runblack/Black/DialogBoxOptions</code> | <code>public: void __thiscall DialogBoxOptions::ReadRegistrySettings(void)</code> | 651 |
| 97.47% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::LevelGroup::PlaceCitadels(int, char *, float)</code> | 739 |
| 97.45% | <code>runblack/Black/CameraEditor</code> | <code>public: static struct GCameraEditor::InfoTrack * __cdecl GCameraEditor::GetTrack(char *)</code> | 454 |
| 97.43% | <code>runblack/Lionhead/LH3DLib/development/LH3DMesh</code> | <code>void __fastcall ComputeNornal(struct LH3DMesh *)</code> | 3579 |
| 97.36% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHPOP3</code> | <code>public: enum LH_RETURN __thiscall LHPOP3::GetMailNameSubject(long, class LHPOP3Mail &amp;, enum LH_POP3_ACTION *)</code> | 897 |
| 97.36% | <code>runblack/Lionhead/LHLib/ver5.0/LHText</code> | <code>public: int __thiscall LHText::DrawSimple(long, long, char *, struct LHColor *, int)</code> | 543 |
| 97.35% | <code>runblack/Lionhead/LHLib/ver5.0/LHScript</code> | <code>public: long __thiscall LHScriptX&lt;char&gt;::GetNextWord(char **, char *, unsigned char *)</code> | 544 |
| 97.33% | <code>runblack/Lionhead/LH3DLib/development/LandBlock</code> | <code>public: void __fastcall LandBlock::CreateListPolyUnclipped(enum LandBlock::LandMeshLOD)</code> | 2296 |
| 97.26% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHPOP3</code> | <code>public: enum LH_RETURN __thiscall LHPOP3::SendCommandAsync(char *, char **, bool)</code> | 1068 |
| 97.21% | <code>runblack/Lionhead/LH3DLib/development/LH3DDivers</code> | <code>public: static struct LH3DJustFootPrint * __cdecl LH3DJustFootPrint::Create(class LH3DObject *)</code> | 903 |
| 97.17% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHMail</code> | <code>public: virtual enum LH_RETURN __thiscall LHMailPOP3::DriverCheckMails(void)</code> | 972 |
| 97.17% | <code>runblack/Black/Town</code> | <code>public: virtual int __thiscall Town::Save(class GameOSFile &amp;)</code> | 1817 |
| 97.11% | <code>runblack/Black/PCMain</code> | <code>enum LH_ASSERT_RETURN __cdecl FullScreenAssertFunction(char *, char *, unsigned short, char *, int)</code> | 1109 |
| 97.09% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::AttemptAttack(long, float)</code> | 1676 |
| 97.09% | <code>runblack/Lionhead/LH3DLib/development/LandBlock</code> | <code>public: void __fastcall LandBlock::CreateListPoly(enum LandBlock::LandMeshLOD)</code> | 3234 |
| 97.06% | <code>runblack/Black/CameraModeNew3</code> | <code>public: static void __cdecl CameraModeNew3::TriconDraw(void)</code> | 1236 |
| 97.05% | <code>runblack/Lionhead/LHLib/ver5.0/LHDrawSprite</code> | <code>public: enum LH_RETURN __thiscall LHDraw::OneColorSprite16(long, long, struct LHSprite *, class LHPixel16, unsigned long)</code> | 1202 |
| 97.04% | <code>runblack/Black/CameraEditor</code> | <code>public: static void __cdecl GCameraEditor::GetSelected(long, struct GCameraEditor::TName *)</code> | 922 |
| 97.03% | <code>runblack/Black/Creature3D</code> | <code>public: void __thiscall LH3DCreature::DoKickingAction(void)</code> | 2381 |
| 97.00% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHTransport</code> | <code>public: class LHNetEvent * __thiscall LHTransport::GetFirstEventOfType(enum LH_NETEVENT_TYPE)</code> | 142 |
| 96.93% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::Level::GenerateHeightMap(char *, bool, float)</code> | 602 |
| 96.93% | <code>runblack/Lionhead/LH3DLib/development/LandBlock</code> | <code>public: int __thiscall LandBlock::Draw(void)</code> | 4531 |
| 96.83% | <code>runblack/Lionhead/LHLib/ver5.0/LHScreen</code> | <code>public: int __thiscall LHScreen::RunInMSWindow(int)</code> | 229 |
| 96.82% | <code>runblack/Black/CreatureMentalSaveAndLoad</code> | <code>public: virtual void __thiscall Creature::ResolveLoad(void)</code> | 1492 |
| 96.81% | <code>runblack/Lionhead/LH3DLib/development/PhysOb</code> | <code>public: void __thiscall PhysOb::PrepareForDraw(class LH3DObject *, float)</code> | 690 |
| 96.80% | <code>runblack/Lionhead/LH3DLib/development/MeshIntersect</code> | <code>public: int __thiscall MeshIntersect::CreateFromTextureRef(struct LH3DMesh *, struct LHMatrix *, struct TextureRef *)</code> | 1095 |
| 96.70% | <code>runblack/Black/CameraModeNew3</code> | <code>public: static void __cdecl CameraModeNew3::DrawHandTricon(void)</code> | 1275 |
| 96.69% | <code>runblack/Black/VillagerCheck</code> | <code>public: int __thiscall Villager::CheckInteractWithAbode(void)</code> | 355 |
| 96.59% | <code>runblack/Black/GJBaseUtils</code> | <code>public: static bool __cdecl GJUtils::FindIntersect(class TSphere const &amp;, struct LHPoint const &amp;, struct LHPoint const &amp;, float, struct LHPoint *)</code> | 757 |
| 96.51% | <code>runblack/Black/Packet</code> | <code>public: void __thiscall GPacket::ProcessPacket(unsigned char)</code> | 6980 |
| 96.49% | <code>runblack/Lionhead/LH3DLib/development/LH3DPrimitive</code> | <code>public: void __thiscall LH3DPrimitive::DrawSnow(void)</code> | 5059 |
| 96.47% | <code>runblack/Black/CreatureReaction</code> | <code>public: void __thiscall Creature::SetupReactToNastyMagic(class Reaction *, enum MAGIC_TYPE, class GameThingWithPos *)</code> | 621 |
| 96.46% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHTransport</code> | <code>public: virtual int __thiscall LHAsyncTransport::WaitForEvent(enum LH_NETEVENT_TYPE, unsigned long)</code> | 575 |
| 96.45% | <code>LHLog/Lionhead/LHLog/ver4.0/LogUtils</code> | <code>enum LH_RETURN __cdecl RegistryRetrieveVal(char *, char *, unsigned char *, unsigned long *, unsigned long)</code> | 1044 |
| 96.44% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHConnectionServer</code> | <code>public: enum LH_RETURN __thiscall LHConnectionServer::BaseAddConnection(class LHConnection *)</code> | 604 |
| 96.38% | <code>runblack/Black/CreatureSelect</code> | <code>public: virtual void __thiscall CreatureSelect::ClickFunction(int, int, int)</code> | 224 |
| 96.26% | <code>runblack/Lionhead/LHLib/ver5.0/LHDrawScaledSprite</code> | <code>public: enum LH_RETURN __thiscall LHDraw::OneColorScaledSprite16(long, long, unsigned long, unsigned long, struct LHSprite *, class LHPixel16, unsigned long)</code> | 1522 |
| 96.10% | <code>runblack/Black/frontend</code> | <code>public: void __thiscall TattooEditor::UpdateC3D(void)</code> | 1452 |
| 96.09% | <code>runblack/Lionhead/LH3DLib/development/LH3DPolygonIsland</code> | <code>public: void __thiscall LH3DPolygonIsland::Level::GenerateMap(void)</code> | 780 |
| 96.06% | <code>runblack/Black/Creature</code> | <code>public: void __thiscall Creature::FinishActionSuccessfully(void)</code> | 734 |
| 95.99% | <code>runblack/Black/GestureSystemResult</code> | <code>public: void __thiscall GestureSystem::fn_0057B0E0(struct LHRegion *, class GestureSystemData *)</code> | 892 |
| 95.95% | <code>LHMultiplayer/Lionhead/LHMultiplayer/ver4.0/LHHttp</code> | <code>public: enum LH_RETURN __thiscall LHHttp::GetServerResponseHeader(unsigned short *)</code> | 1175 |
| 95.90% | <code>runblack/Black/VillagerReaction</code> | <code>public: int __thiscall Villager::PerformBewilderedByMagicTreeReaction(void)</code> | 444 |
| 95.69% | <code>runblack/Black/LoadingScreen</code> | <code>void __cdecl RenderLoadingFrame(bool)</code> | 829 |
| 95.63% | <code>runblack/Lionhead/LH3DLib/development/CollideBox</code> | <code>public: int __thiscall CollideBox::GetNearestImpactPoint(struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, struct LHPoint &amp;, float &amp;)</code> | 867 |
| 95.48% | <code>runblack/Black/GameStatsFrontEnd</code> | <code>public: static unsigned int __stdcall MultiplayerConditionBox::ConditionDraw(struct SetupList *, int, int, int, int, int, int, int)</code> | 495 |
| 95.39% | <code>runblack/Black/GSLobbybox</code> | <code>public: void __thiscall GSLobbyBox::SendMessageA(void)</code> | 486 |
| 95.29% | <code>runblack/Black/CreatureMentalSaveAndLoad</code> | <code>public: unsigned long __thiscall Creature::SaveMindToMemory(char **)</code> | 441 |
| 95.23% | <code>runblack/Lionhead/LH3DLib/development/LH3DIsland</code> | <code>public: static int __fastcall LH3DIsland::RayCast(struct LHPoint const &amp;, struct LHPoint const &amp;, float *, float *)</code> | 303 |
| 95.22% | <code>runblack/Lionhead/LHLib/ver5.0/LHText</code> | <code>public: int __thiscall LHText::Draw(long, long, char *, unsigned long)</code> | 1078 |
| 95.04% | <code>runblack/Black/CameraEditor</code> | <code>public: static void __cdecl GCameraEditor::SaveSegments(void *, int)</code> | 720 |

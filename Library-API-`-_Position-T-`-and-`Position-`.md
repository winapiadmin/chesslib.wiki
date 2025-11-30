```
template <typename PieceC, typename> // <PieceC, SFINAE>
class _Position {
    template <MoveGenType type = MoveGenType::ALL, Color c> __FORCEINLINE void legals(Movelist &out) const;

    template <MoveGenType type = MoveGenType::ALL> __FORCEINLINE void legals(Movelist &out) const;

    template <bool Strict = true> void doMove(const Move &move);

    template <bool RetAll = false> inline auto undoMove() -> std::conditional_t<RetAll, HistoryEntry<PieceC> &, void>;

    __FORCEINLINE void doNullMove();

    __FORCEINLINE Bitboard pieces() const;

    template <PieceType pt> __FORCEINLINE Bitboard pieces(Color c) const;

    template <Color c> __FORCEINLINE Bitboard pieces(PieceType pt) const;

    template <PieceType pt, Color c> inline Bitboard pieces() const;

    __FORCEINLINE Bitboard pieces(PieceType pt, Color c) const;

    __FORCEINLINE Bitboard pieces(PieceType pt) const;

    template <typename... PTypes, typename = std::enable_if_t<(std::is_integral_v<PTypes> && ...)>> [[nodiscard]] __FORCEINLINE Bitboard pieces(PTypes... ptypes) const;

    template <typename... PTypes, typename = std::enable_if_t<(std::is_integral_v<PTypes> && ...)>> [[nodiscard]] __FORCEINLINE Bitboard pieces(Color c, PTypes... ptypes) const;

    // Description: is sq `square` attacked by `color` when you can't go through any square of `occupied`
    [[nodiscard]] __FORCEINLINE Bitboard attackers(Color color, Square square, Bitboard occupied) const;
    // attackers(by, sq)!=0
    [[nodiscard]] __FORCEINLINE bool isAttacked(Square sq, Color by) const noexcept;
    // isAttacked with bitboard
    [[nodiscard]] __FORCEINLINE bool isAttacked(Square sq, Color by, Bitboard occupied) const noexcept;
    // attackers(color, square, occ())
    [[nodiscard]] __FORCEINLINE Bitboard attackers(Color color, Square square) const;

    // Place piece `pt` color `c` into the square `sq`
    template <PieceType pt> __FORCEINLINE void placePiece(Square sq, Color c);
    // Remove piece `pt` color `c` into the square `sq` (ignores NO_PIECE_TYPE)
    template <PieceType pt> __FORCEINLINE void removePiece(Square sq, Color c);
    // Non-templated version of placePiece
    __FORCEINLINE void placePiece(PieceType pt, Square sq, Color c);
    // Non-templated version of removePiece
    __FORCEINLINE void removePiece(PieceType pt, Square sq, Color c);
    // Occupation of color c
    __FORCEINLINE Bitboard occ(Color c) const;
    // Occupation of entire board
    __FORCEINLINE Bitboard occ() const;
    // Get the piece on square `s`
    PieceC piece_on(Square s) const;
    // Get side to move.
    __FORCEINLINE Color sideToMove() const;
    // Zobrist key.
    __FORCEINLINE uint64_t hash() const;
    // Wrapper for SF
    __FORCEINLINE uint64_t key() const;
    // Wrapper for SF
    __FORCEINLINE Color side_to_move() const;
    // Wrapper for SF
    __FORCEINLINE Square ep_square() const;
    // Get the first square of the piece `pt`
    template <PieceType pt> __FORCEINLINE Square square(Color c) const;
    // King square of color c, the first square (just in case multiple kings)
    __FORCEINLINE Square kingSq(Color c) const;
    // checkers of the position
    __FORCEINLINE Bitboard checkers() const;
    // Pin mask, including king and pinner
    __FORCEINLINE Bitboard pin_mask() const;
    // Constructor from FEN
    _Position(std::string fen);
    // Check if a move is capture
    __FORCEINLINE bool isCapture(Move mv) const;
    // Wrapper for minor text changes
    __FORCEINLINE bool is_capture(Move mv) const;
    // Wrapper for python-chess: Check if move `mv` is castling (ignores legality nor pseudo-legality)
    __FORCEINLINE bool is_zeroing(Move mv) const;
    // Provide the FEN of current position
    std::string fen() const;
    // Halfmove clock of current position
    __FORCEINLINE uint8_t halfmoveClock() const;
    // Fullmove number
    __FORCEINLINE uint16_t fullmoveNumber() const;
    // Wrapper for SF
    __FORCEINLINE uint8_t rule50_count() const;
    // Castling rights for color `c`
    __FORCEINLINE CastlingRights castlingRights(Color c) const;
    // Castling rights for both
    __FORCEINLINE CastlingRights castlingRights() const;
    // Wrapper for python-chess: Check if the move is castling
    __FORCEINLINE bool is_castling(Move mv) const;
    // Wrapper for SF: Internal data
    __FORCEINLINE const HistoryEntry<PieceC> &state() const;
    // Wrapper for chess-library: Recompute zobrist, but not store it
    uint64_t zobrist() const;
    // Get the piece at square `sq`
    __FORCEINLINE PieceC piece_at(Square sq) const;
    // Wrapper for chess-library: Same as `piece_at`
    __FORCEINLINE PieceC at(Square sq) const;
    // Wrapper for chess-library: Get en passant square
    __FORCEINLINE Square enpassantSq() const;
    // Wrapper for python-chess: The legal castling rights being invalidated due to standard chess rules
    CastlingRights clean_castling_rights() const;
    // some wrappers for FEN setup
    void setFEN(const std::string &str);
    __FORCEINLINE void set_fen(const std::string &str);
    // Wrapper for python-chess: Move making from UCI
    Move parse_uci(std::string) const;
    Move push_uci(std::string);
    // Return the EP square if it's legal, SQ_NONE otherwise
    Square _valid_ep_square() const;
    // Wrapper from SF: Count amount of `pt`
    template <PieceType pt> __FORCEINLINE int count() const;
    // Count amount of `pt` from color `c`
    template <PieceType pt, Color c> __FORCEINLINE int count() const;
    // Non-templated color version of count<PieceType, Color>
    template <PieceType pt> __FORCEINLINE int count(Color c) const;
    // Fully runtime version
    __FORCEINLINE int count(PieceType pt, Color c) const;
    // Wrapper from python-chess: count plies of the position
    __FORCEINLINE int ply() const;
    // Wrapper from python-chess: Check if the current position is insufficient
    bool is_insufficient_material(Color c) const;
    // Wrapper from chess-library: same as is_insufficient_material
    __FORCEINLINE bool isInsufficientMaterial(Color c) const;
    // some text deriatives
    __FORCEINLINE bool hasInsufficientMaterial(Color c) const;
    __FORCEINLINE bool has_insufficient_material(Color c) const;
    __FORCEINLINE bool is_insufficient_material() const;
    // Wrapper from chess-library: Check if the king is in check.
    __FORCEINLINE bool inCheck() const;
    __FORCEINLINE bool is_check() const;
    // Wrapper from python-chess: Check if the color `c` has castling rights
    __FORCEINLINE bool has_castling_rights(Color c) const;
    // Wrapper from python-chess: Check if the color `c` has kingside/queenside castling rights
    __FORCEINLINE bool has_kingside_castling_rights(Color c) const;
    __FORCEINLINE bool has_queenside_castling_rights(Color c) const;
    // Wrapper from SF: Check if the current position have been repeated `ply` times, or at least one time
    __FORCEINLINE bool is_repetition(int ply) const;
    __FORCEINLINE bool is_draw(int ply) const;
    __FORCEINLINE bool has_repeated() const;
    // Wrapper from python-chess: Check if the position have reached `n`, or 75, or 50 halfmoves
    __FORCEINLINE bool _is_halfmoves(int n);
    __FORCEINLINE bool is_seventyfive_moves(int n);
    __FORCEINLINE bool is_fifty_moves(int n);
    // Wrapper from python-chess: Check if the position have repeated 5 times
    __FORCEINLINE bool is_fivefold_repetition();
    // Wrapper from python-chess: like isAttacked
    __FORCEINLINE bool is_attacked_by(Color color, Square sq, Bitboard occupied = 0) const;
    // Wrapper from python-chess: Check if you're checking opponent when side to move is YOU
    __FORCEINLINE bool was_into_check() const;
    // Wrapper from python-chess: like attackers
    __FORCEINLINE Bitboard attackers_mask(Color color, Square square, Bitboard occupied) const;
    // Wrapper from python-chess: UNDOCUMENTED
    __FORCEINLINE bool _attacked_for_king(Bitboard path, Bitboard occupied) const;
    // Wrapper from SF (slightly different): Calculate the material-only key
    __FORCEINLINE Key material_key() const;
    // Wrapper from python-chess (poorly implemented, WIP): Check if the current position is legal for some basic validity requirements
    // Less strict conformant from FIDE with pieces/color<16, pawns/color<8 with Strict=false (enabled by default)
    template <bool Strict = false> bool is_valid() const;
}
using Position=_Position<EnginePiece>;
```